# Proyecto final · ComidaYa · Reto 5: «Los restaurantes con POS y la app de repartidores»

---

## 0. Portada

| Campo | Valor |
|---|---|
| Grupo | A |
| Reto | 5 · «Los restaurantes con POS y la app de repartidores» · Legado y comunicación (S7–S8) |
| Versión del documento | v2.0 (ampliada con secuencia, contratos ejecutables, observabilidad y pruebas) |
| Fecha de entrega | 2026-12-20 |

**Integrantes y autoría.** *(Distribución sugerida — ajustar según participación real antes de entregar)*

| Integrante | Rol en el grupo | Secciones que escribió / revisó |
|---|---|---|
| Aliaga Taborga Ericka Valeria | Diagnóstico y reproducción de incidentes | Secciones 1 y 2; pruebas de caracterización |
| Alvarado Ramos Juan José | Integración con legado (ACL y Strangler) | Secciones 3.1, 3.2 y ADR-001 |
| Apaza Cora Mónica Gabriela | Comunicación, eventos y contratos | Secciones 3.3, 3.4, ADR-002 y ADR-003 |
| Araya Cory Albert Omar | Arquitectura C4, observabilidad y riesgos | Secciones 5, 6, 3.5 (Observabilidad) y 3.6 (Pruebas) |

**Alcance.** Miramos cómo ComidaYa se integra con el **POS legado** de los restaurantes grandes (Pollos Copacabana) y cómo se comunican los módulos entre sí y con la **app de repartidores** de otra empresa: `src/restaurantes/`, `src/carrito/`, `src/pedidos/`, `src/notificaciones/`, `src/repartidor/`, `src/reportes/`, `src/calificaciones/`, `public/app.js` y `simuladores/pos-legado.ts`. Todas las líneas citadas son las del **ComidaYa v0** entregado por el docente.

### Resumen ejecutivo

| Problema central | Incidentes | Solución propuesta | Resultado esperado |
|---|---|---|---|
| El protocolo del POS legado está disperso, mal traducido, sin caché ni *timeout* | INC-02, INC-15, INC-24 | **Capa Anticorrupción (ACL)** en `src/integraciones/pos/` + **Strangler Fig** en 5 fases con *feature toggles* | Precios correctos (`35,50`), un solo lugar de traducción y consultas al POS reducidas a 1 por local cada 5 min |
| Confirmar un pedido depende síncronamente del push y del POS, y cobra antes de guardar | INC-07, INC-15 | **Orden atómico** (`PENDIENTE_DE_PAGO` → cobrar → `CONFIRMADO` + *outbox*) y **eventos de dominio** en proceso | Si cae el push o el POS, el pedido no se pierde ni se duplica el cobro |
| El cliente consulta cada 3 s para ver cambios de estado | INC-20 | **SSE** (`GET /api/pedidos/{id}/seguimiento`) alimentado por los eventos del pedido | De ~800 peticiones por pedido a 1 conexión y ~5 mensajes |
| La app externa y otros módulos dependen de `pedidos.json` y de estados internos | INC-08, INC-27 | **API REST v1** con DTO propio, **contrato guiado por el consumidor**, *webhook* HMAC y puerto `ConsultaDePedidos` (CQS) | Evolución sin romper a la otra empresa y sin exponer datos de pago ni del POS |

---

## 1. Diagnóstico

| ID | Incidente | Evidencia | Principio / patrón / atributo | Qué pasa y por qué | Cómo lo comprobaron | Impacto |
|---|---|---|---|---|---|---|
| D-01 | INC-02, INC-24 | `src/restaurantes/restaurantes.controller.ts:50-59`, `src/carrito/carrito.controller.ts:56-67`, `src/pedidos/pedidos.service.ts:145-156` | Sin capa anticorrupción (ACL); el modelo del legado está desparramado (*shotgun surgery*) | **Tres** piezas de ComidaYa conocen el protocolo del POS: la URL (`/pos/carta`, `/pos/comanda`), el CSV separado por `;`, el orden de las columnas (`[cod, descripcion, precio, disp]`), el texto de la comanda (`LOCAL\|PEDIDO\|COD x CANT\|CLIENTE`) y la respuesta `OK;000123`. Cada una lo traduce por su cuenta, dentro de un controlador o del servicio de pedidos. Si el POS agrega una columna o cambia el separador, hay que encontrar y corregir tres archivos, y uno es el núcleo del pedido. | `grep -rn "4101\|/pos/" src public` devuelve exactamente esos tres archivos. Comparamos cada uno con el formato que documenta `simuladores/pos-legado.ts:1-12`. | Equipo: cualquier cambio del proveedor del POS obliga a tocar menú, carrito y pedidos. Restaurante: errores de traducción distintos en cada pantalla. |
| D-02 | INC-02 | `src/restaurantes/restaurantes.controller.ts:57`, `src/carrito/carrito.controller.ts:64` | Traducción incorrecta del modelo del legado (corrección del precio) | El POS manda los precios con **coma decimal** (`35,50`, `simuladores/carta-0457.csv:3`). Las dos traducciones usan `parseFloat(precio)`, que se detiene en la coma: `parseFloat("35,50")` es `35`. El carrito guarda ese precio como `precioUnitario` y el pedido cobra sobre él. | Con los simuladores: `GET /api/restaurantes/R-03/menu` devuelve `COMBO FAMILIAR` con `"precio": 35`; `POST /api/carrito/items` con `PLT002` deja `"precioUnitario": 35`. La carta del POS dice `35,50`. | Restaurante: pierde Bs 0,50 por cada combo (y cualquier precio con centavos). Cliente: ve un precio que no es el de la caja. |
| D-03 | INC-02 | `src/restaurantes/restaurantes.controller.ts:57`, `src/pedidos/pedidos.service.ts:184` | El modelo del legado se filtra hasta el cliente (fuga de abstracción) | La traducción copia los conceptos del POS tal cual: el nombre en MAYÚSCULAS (`descripcion`), el código interno del POS como `id` del plato (`PLT001`) y una categoría inventada `'POS'` (el POS no tiene categorías). Además, el código de comanda del POS (`comandaPos`) se guarda en el pedido y viaja en la respuesta de `POST /api/pedidos`, en `GET /api/pedidos/{id}` y hasta la app de repartidores. | El menú de R-03 muestra `"nombre": "POLLO 1/4 CON PAPAS"`, `"categoria": "POS"` en los 4 platos. La respuesta de la app de repartidores incluye `"comandaPos"` (ver D-12). | Cliente: la carta se ve "rota" (todo en mayúsculas, categoría "POS"). Consumidores de la API: dependen de un dato interno del POS. |
| D-04 | — | `src/restaurantes/restaurantes.controller.ts:54-57` y `src/carrito/carrito.controller.ts:61-64` | DRY en la traducción; dos traductores que ya divergen | Las dos traducciones de la carta no son iguales: el menú salta la cabecera por posición y compara `disp === 'S'`; el carrito busca la fila con `startsWith(codigo + ';')` y compara `disp.trim() === 'S'`. Si el POS responde con saltos de línea Windows (`\r\n`), el menú marcaría como no disponibles **todos los platos menos el último** (`'S\r' !== 'S'`; al último, `trim()` le quita el `\r`) mientras el carrito los sigue aceptando. | Comparación línea a línea. **Hoy no se ve**, porque la carta del simulador usa `\n`. Lo provocamos con un intermediario entre ComidaYa y el POS que cambia `\n` por `\r\n`: el menú mostró `PLT001` con `"disponible": false` y el carrito lo aceptó con `201`. | Equipo: una misma regla del legado escrita dos veces, y ya hay dos versiones. Cliente: pantallas que se contradicen ante un cambio menor del POS. |
| D-05 | — | `src/pedidos/pedidos.service.ts:74` | Invariante no verificado para los platos del POS | Al confirmar, la disponibilidad solo se revisa contra `platos.json`; para los platos del POS el código hace `continue` (*"los platos del POS no se controlan aquí"*). Si un plato pasó a `N` en la caja después de que el cliente lo agregó al carrito, el pedido se cobra igual. | Reproducido: agregamos `PLT001` con disponibilidad `S`, el POS pasó a responder `N` y confirmamos → `201`, `CONFIRMADO`, cobro de Bs 36,76. Control: agregar el mismo plato ya en `N` responde `400`. | Restaurante: recibe comandas de platos que no tiene. Cliente: paga un plato que el local no puede preparar. |
| D-06 | — | `src/restaurantes/restaurantes.controller.ts:52-54`, `src/pedidos/pedidos.service.ts:150-155` | Falla del legado tragada en silencio (*fail-open*); disponibilidad y corrección | Ninguna llamada al POS revisa `respuesta.ok`. Si el POS responde `503 ERR;SISTEMA OCUPADO`: el menú parsea ese texto como si fuera la carta y devuelve **200 con cero platos**; el pedido toma `split(';')[1]` de la respuesta de error y queda **CONFIRMADO con `comandaPos: "SISTEMA OCUPADO"`**, aunque la comanda nunca llegó a la cocina. | Con el POS en `fallaPorcentaje: 100`: menú `200` con `"platos": []`; `POST /api/pedidos` a R-03 → `201`, `"estado": "CONFIRMADO"`, `"comandaPos": "SISTEMA OCUPADO"`, y `GET /pos/comandas` del POS está vacío. | Cliente: pagó un pedido que la cocina nunca recibió. Restaurante: ve el pedido en ComidaYa, pero nada le avisa que la comanda no llegó a su POS. Operaciones: no hay ninguna alerta. |
| D-07 | INC-15, INC-24 | `src/restaurantes/restaurantes.controller.ts:51-52`, `src/carrito/carrito.controller.ts:60`, `src/pedidos/pedidos.service.ts:150` | Llamada síncrona en el camino crítico, sin caché ni *timeout*; acoplamiento temporal | La carta se pide al POS **en cada consulta** (el propio comentario lo dice, línea 51) y **otra vez** en cada "agregar al carrito", que descarga la carta completa para encontrar un plato. Confirmar el pedido espera la respuesta de la comanda. Ninguna llamada tiene *timeout*: si el POS tarda, ComidaYa tarda lo mismo; si se cuelga, la petición queda colgada. Nuestras consultas sin caché, además, son las que cargan al POS (INC-24), que entonces responde más lento a las comandas (INC-15). | Con el POS a 2000 ms (`POST /_config {"latenciaMs": 2000}`): ver el menú tardó 2006 ms, agregar un plato 2010 ms y confirmar 2018 ms, con la pasarela y los mapas a 0 ms. `GET /_consultas` del POS: 2 consultas de carta para **un** menú y **un** plato agregado. | Cliente: confirmaciones de varios segundos y reintentos del botón "pagar". Restaurante: su POS se satura los viernes. |
| D-08 | INC-07 | `src/pedidos/pedidos.service.ts:158-165`, `src/notificaciones/notificador.ts:16-17` | Acoplamiento temporal: un **aviso** tratado como paso esencial | El aviso push al cliente y al restaurante se hace con `await`, dentro del mismo flujo y sin manejo de error. Si el servicio push no responde, `enviarPush` lanza una excepción que nadie atrapa y todo `crear()` termina en **500**. Que el cliente reciba una notificación no es necesario para que el pedido exista, pero hoy el pedido depende de ella. | `PUSH_FALLA=true` y `POST /api/pedidos` → `500 Internal server error`. | Cliente: ve un error aunque su pedido "debería" haberse hecho. Negocio: una caída de un proveedor secundario detiene todas las ventas. |
| D-09 | INC-07 | `src/pedidos/pedidos.service.ts:121`, `:141-142`, `:148-156`, `:189-191` | Orden de los pasos sin atomicidad ni compensación (consistencia) | El método **cobra** (121), marca al repartidor `OCUPADO` (141-142) y manda la comanda al POS (148-156) **antes** de guardar el pedido (189-191). Si un paso intermedio lanza un error (D-08, POS inalcanzable, mapas), los efectos anteriores ya ocurrieron y no se deshacen: queda un cobro aprobado sin pedido, un repartidor ocupado sin pedido, una comanda en la cocina sin pedido y el carrito todavía lleno, listo para pagar otra vez. | Con `PUSH_FALLA=true`, Jorge pide 2 × PLT001 a R-03: respuesta `500`; `pagos.json` pasa de 0 a 1 cobro (`QR-…`, `"estado": "APROBADO"`, `66.16`); `pedidos.json` sigue con 0; `REP-1` queda `OCUPADO`; `GET /pos/comandas` tiene `0457\|PED-…\|PLT001x2\|JORGE TICONA`; el carrito conserva su ítem. | Cliente: pagó y "su pedido no aparece por ningún lado". Repartidor: bloqueado toda la noche. Restaurante con POS: cocina un pedido que no existe en ComidaYa. |
| D-10 | INC-07 | `src/pedidos/pedidos.service.ts:10`, `:21` | Dependencia directa del emisor hacia sus receptores (DIP; acoplamiento entre módulos) | `PedidosService` importa y crea él mismo el `NotificadorPush` (`new NotificadorPush()`). El núcleo del pedido sabe **quién** debe enterarse y **cómo**. Agregar un SMS, un WhatsApp o avisar a la app de repartidores obliga a tocar el método de crear pedido, que ya es el más riesgoso del sistema. No existe ningún evento: nadie puede reaccionar a "se confirmó un pedido" sin que Pedidos lo llame. | Lectura de código y búsqueda: `grep -rn "enviarPush\|NotificadorPush" src` solo aparece en `pedidos.service.ts` y en el propio notificador. | Equipo: cada nuevo aviso es un cambio en el núcleo. Negocio: integrar a terceros (app de repartidores) es caro. |
| D-11 | INC-20 | `public/app.js:149-152`; `src/pedidos/pedidos.service.ts:231-249`; `src/repartidor/repartidor.controller.ts:35-36`, `:48-49` | Comunicación por *polling*; los cambios de estado no se publican | Ningún cambio de estado (`cambiarEstado`, `recoger`, `entregar`) avisa a nadie: solo reescribe `pedidos.json`. La única forma en que el cliente se entera es preguntando: el frontend hace `GET /api/pedidos/{id}` **cada 3 segundos** mientras la vista está abierta. Un pedido cambia de estado unas 5 veces en ~40 min, pero genera unas 800 consultas. | Lectura de código (`setInterval(..., 3000)`) y cálculo: 20 peticiones por minuto por cliente que sigue un pedido. Con el seguimiento abierto en el navegador se ve una petición cada 3 s en la pestaña Red. | Infraestructura: el 70 % de las peticiones del viernes son consultas repetidas. Cliente: se entera hasta 3 s tarde y solo con la pantalla abierta. |
| D-12 | INC-27 | `src/repartidor/repartidor.controller.ts:18-22` | API para un tercero sin contrato, sin versión y sin DTO (*Open Host Service* ausente; confidencialidad) | `GET /api/repartidor/pedidos` devuelve el **objeto interno** del pedido, tal como está guardado en `pedidos.json`. No hay versión en la ruta ni un formato propio para la app de repartidores: cualquier cambio interno es un cambio de la API. Además expone datos que un repartidor no necesita (pagos, cupones, montos del cliente, datos del POS). | Como Marco (`REP-1`), con un pedido de Valeria en `LISTO`: la respuesta incluye `clienteId`, `subtotal`, `servicio`, `descuento`, `total`, `cupon: "BIENVENIDA10"`, `pagoId: "QR-…"` y `comandaPos`, junto con lo que sí necesita (dirección, ítems, propina). | Empresa de la app: "cada vez que ComidaYa cambia algo, se nos rompe la app". Cliente: sus datos de pago circulan por un sistema externo. |
| D-13 | INC-27 | `src/repartidor/repartidor.controller.ts:21`, `src/reportes/reportes.controller.ts:3`, `:19-20`, `src/calificaciones/calificaciones.controller.ts:25-32` | Base de datos de integración compartida: varios módulos dependen del formato de `pedidos.json` | Cuatro módulos leen o escriben `pedidos.json` directamente, cada uno con los nombres de campo que conoce: repartidor filtra por `p.repartidorId` y `p.estado`; la liquidación suma `o.subtotal` de los `ENTREGADO`; calificaciones usa `pedido.clienteId`, `restauranteId`, `repartidorId` y `estado`. Ningún módulo es dueño del formato ni ofrece una consulta de solo lectura. Reportes incluso importa una constante del servicio de pedidos (`COMISION_PLATAFORMA`). Renombrar un campo en pedidos rompe a todos **el mismo día**, sin que el compilador avise (todo es `any`). | `grep -rn "pedidos.json" src`: 16 accesos en 4 archivos. Además renombramos campos en `datos/pedidos.json`, sin tocar el código: sin `repartidorId`, Marco pasa de ver 1 pedido a ver 0; sin `subtotal`, la liquidación devuelve `"ventas": null`; sin `clienteId`, calificar responde `403`. | Repartidores: dejan de ver sus pedidos. Operaciones: la liquidación devuelve `null`. Clientes: no pueden calificar. Exactamente lo que reporta INC-27. |
| D-14 | INC-08 | `src/repartidor/repartidor.controller.ts:35` vs `src/pedidos/pedidos.service.ts:16`, `:260` | Vocabulario de estados no compartido entre módulos (sin contrato interno) | El módulo de repartidor escribe el estado **`EN_RUTA`**, que no existe en la lista oficial `ESTADOS` (Pedidos usa **`EN_CAMINO`**). Como `cancelar()` solo bloquea `EN_CAMINO`, `ENTREGADO` y `CANCELADO`, un pedido que el repartidor ya recogió se puede cancelar. Y la app de repartidores recibe un estado que no está documentado en ningún lado. | Pedido de Valeria → `LISTO` → Marco hace `POST /api/repartidor/pedidos/{id}/recoger` → `"estado": "EN_RUTA"` → Valeria hace `POST /api/pedidos/{id}/cancelar` → `201`, `"estado": "CANCELADO"`. | Restaurante y repartidor: pierden la comida y el viaje (INC-08). App de repartidores: estados imprevisibles. |
| D-15 | INC-13 (en parte) | `src/pedidos/pedidos.service.ts:251-266`, `src/repartidor/repartidor.controller.ts:21` | Sin eventos: la cancelación no llega a quienes deben reaccionar | `cancelar()` solo cambia el estado a `CANCELADO`. No libera al repartidor, no avisa a la cocina del POS ni pide la devolución del pago. La lista del repartidor solo excluye los `ENTREGADO`, así que el pedido cancelado le sigue apareciendo. | Valeria pidió a Don Tito, el pedido se asignó a Marco y luego se canceló: Marco siguió `OCUPADO` en `datos/repartidores.json`, `GET /api/repartidor/pedidos` le siguió mostrando el pedido en `CANCELADO` y el pago quedó `APROBADO`. | Repartidor: ocupado con un pedido que ya no existe (INC-13). Restaurante con POS: puede cocinar algo cancelado. Cliente: no recibe su dinero. |

---

## 2. Relación incidentes → causas

Para reproducir: Terminal 1 `pnpm simuladores`, Terminal 2 `pnpm start` (o `PUSH_FALLA=true pnpm start` para INC-07). Iniciar sesión con `curl -s -X POST localhost:3000/api/login -H 'content-type: application/json' -d '{"email":"jorge@comidaya.test","password":"demo1234"}'` y usar el `token` como `-H "authorization: Bearer $TOKEN"`. Nosotros corrimos los mismos pasos también con el arnés de las pruebas de contrato (`test/ayudas/entorno.ts`), que levanta los tres simuladores y ComidaYa con datos temporales.

| Incidente | Lo explica | Cómo se reproduce (pasos o petición) |
|---|---|---|
| **INC-02** · Pollos Copacabana: "El Combo Familiar cuesta Bs 35,50 y la app lo cobra a Bs 35. La carta se ve en MAYÚSCULAS y con la categoría 'POS'." | D-02 (precio), D-03 (mayúsculas y categoría), D-01 (por qué la traducción vive en controladores) | `GET /api/restaurantes/R-03/menu` → `{"id":"PLT002","nombre":"COMBO FAMILIAR","categoria":"POS","precio":35}`. Luego `POST /api/carrito/items` con `{"platoId":"PLT002","restauranteId":"R-03"}` → `"precioUnitario": 35`. Comparar con `curl 'localhost:4101/pos/carta?local=0457'` → `PLT002;COMBO FAMILIAR;35,50;S`. |
| **INC-07** · Soporte: "El push cayó 20 minutos. 37 clientes pagaron y su pedido no aparece. Quedaron repartidores ocupados sin pedido." | D-08 (el aviso tumba el pedido), D-09 (se cobra y se ocupa al repartidor antes de guardar), D-10 (Pedidos llama directo al notificador) | `PUSH_FALLA=true pnpm start`. Como Jorge: `POST /api/carrito/items` `{"platoId":"PLT001","restauranteId":"R-03","cantidad":2}` y `POST /api/pedidos` `{"direccionId":"DIR-21"}` → `500`. Luego: `datos/pagos.json` tiene un cobro `APROBADO` de `66.16`; `datos/pedidos.json` no tiene el pedido; `datos/repartidores.json` deja a `REP-1` en `OCUPADO`; `curl localhost:4101/pos/comandas` muestra la comanda; `GET /api/carrito` sigue con el ítem. |
| **INC-15** · Soporte: "Los pedidos a Pollos Copacabana tardan hasta 8 segundos en confirmarse. La gente aprieta 'pagar' otra vez." | D-07 (POS síncrono, sin caché ni *timeout*), D-09 (todo en secuencia dentro de la confirmación). Agravado por INC-24: nuestras consultas sin caché saturan el POS. | `curl -X POST localhost:4101/_config -H 'content-type: application/json' -d '{"latenciaMs":2000}'`. Ver el menú de R-03, agregar un plato y confirmar: cada paso tarda lo que tarda el POS (medimos 2006 ms, 2010 ms y 2018 ms). Con las latencias por defecto de la pasarela (200 ms) y de los mapas (150 ms, dos llamadas) la confirmación suma todo en serie; con el POS saturado de un viernes (INC-24) llega a los 8 s. `curl localhost:4101/_consultas` cuenta una consulta de carta por cada vista de menú y por cada plato agregado. |
| **INC-20** · Infraestructura: "El viernes a las 20:00, el 70 % de las peticiones eran `GET /api/pedidos/{id}`." | D-11 (seguimiento por *polling* cada 3 s; ningún cambio de estado se publica) | Abrir "Mis pedidos" en `localhost:3000` después de pedir y mirar la pestaña Red del navegador: una petición `GET /api/pedidos/{id}` cada 3 s, aunque el estado no cambie. Código: `public/app.js:149-152`. Cálculo: 20 peticiones por minuto por pedido seguido. |
| **INC-27** · Empresa de la app de repartidores: "Renombraron un campo y dejamos de ver los pedidos. Recibimos datos que no necesitamos. La liquidación y las calificaciones se rompieron el mismo día." | D-12 (objeto interno sin contrato ni versión), D-13 (`pedidos.json` como base de datos compartida), D-14 (estados no compartidos) | Como Tito: `PATCH /api/pedidos/{id}/estado` `{"estado":"LISTO"}`. Como Marco: `GET /api/repartidor/pedidos` → el pedido completo con `pagoId`, `cupon`, `descuento`, `total`, `comandaPos`. Para el renombre: `grep -rn "pedidos.json" src` muestra que repartidor (filtra por `repartidorId`), reportes (suma `subtotal`) y calificaciones (lee `clienteId` y `estado`) dependen de los mismos nombres de campo. Se reproduce **sin editar el código**, renombrando un campo en `datos/pedidos.json`: `repartidorId` → Marco deja de ver su pedido; `subtotal` → `GET /api/reportes/liquidacion?restauranteId=R-01` devuelve `"ventas": null`; `clienteId` → calificar responde `403`. |

---

## 3. Propuesta

**Idea central.** Dos fronteras con dos direcciones opuestas:
- **Hacia el POS** (ComidaYa es cliente de un sistema que no controla): una **capa anticorrupción** que traduce el POS a nuestro lenguaje en un solo lugar, con caché y *timeout*, y que reemplazamos de a un consumidor con **Strangler Fig**.
- **Hacia los módulos internos y la app de repartidores** (ComidaYa es proveedor): **eventos** para todo lo que es "avisar", **consultas de solo lectura** en lugar de leer `pedidos.json`, y una **API versionada** con contrato guiado por el consumidor.

Regla que guía cada decisión: **lo necesario para responder, se pide; lo demás, se avisa** (Sesión 8).

### 3.1 Capa anticorrupción para el POS

**Dónde vive.** En un módulo nuevo `src/integraciones/pos/`, el **único** lugar de ComidaYa que conoce el POS. El resto del sistema habla con dos **puertos** escritos en el lenguaje de ComidaYa:

```ts
// El lenguaje de ComidaYa: no aparece nada del POS
interface PlatoDeCarta { id: IdPlato; nombre: string; categoria: string; precio: Dinero; disponible: boolean }

interface CartaDeRestaurante {          // consulta (solo lectura)
  cartaDe(restauranteId: string): Promise<CartaVigente>;   // { platos, actualizadaEn, desactualizada: boolean }
}
interface CocinaDeRestaurante {         // comando
  enviarComanda(pedido: PedidoParaCocina): Promise<NumeroDeComanda>;  // lanza CocinaNoDisponible / ComandaRechazada / ComandaIncierta
}
```

| Pieza | Responsabilidad |
|---|---|
| `PosHttpClient` | Solo transporte: hace el `fetch` con **timeout de 2 s para la carta** (hay un cliente esperando) y **de 30 s para la comanda** (nadie la espera, y el POS puede tardar 8 s, INC-15), y devuelve el texto tal cual llega, o un error tipado (`PosNoResponde`, `PosRespondioError`). |
| `TraductorPos` | Funciones puras, probadas con CSV de ejemplo. No sabe de HTTP. |
| `CartaPosAcl` | Implementa `CartaDeRestaurante`: usa el cliente, el traductor y la caché. |
| `CocinaPosAcl` | Implementa `CocinaDeRestaurante`: arma la comanda y traduce la respuesta. |
| `CacheDeCarta` | Guarda la última carta traducida por local (ver ADR-001). |

**Qué traduce.**

| Del POS | A ComidaYa | Regla |
|---|---|---|
| CSV con `;`, columnas por posición | `PlatoDeCarta[]` | Lee la **cabecera** y busca las columnas por nombre (`COD`, `DESCRIPCION`, `PRECIO`, `DISP`). Acepta `\n` y `\r\n` (resuelve D-04). Si falta una columna, error claro, no datos a medias. |
| Código `PLT001` | `IdPlato("PLT001")` | Se conserva, pero fuera de la ACL es un texto opaco que nadie interpreta. Cambiarlo rompería los carritos abiertos y la prueba de contrato del menú, que busca `PLT001`. No choca con los ids propios (`P-101`) y el carrito ya guarda el `restauranteId`. |
| `COMBO FAMILIAR` | `Combo familiar` | Capitalización (ya existe `capitalizar()` en `src/utils/utils.ts:55`). Un nombre comercial por plato se puede sobrescribir desde una tabla del restaurante. |
| `35,50` | `Dinero(35.50)` | Reemplaza la coma decimal antes de convertir y **valida** el resultado: un precio que no es número lanza error, nunca `NaN` ni un valor truncado (resuelve D-02). |
| `S` / `N` | `true` / `false` | Cualquier otro valor lanza `CartaInvalida` (no se interpreta como "no disponible" en silencio). |
| (sin categoría) | `categoria` | El POS no tiene categorías: se asigna desde una tabla de mapeo por local (`PLT* → "Pollos"`, `BEB* → "Bebidas"`), por defecto `"Menú"`. Desaparece `'POS'` (D-03). |
| `PedidoParaCocina` | `0457\|PED-…\|PLT001x2\|JORGE TICONA` | Única función que arma el texto de la comanda. |
| `OK;000123` | `NumeroDeComanda("000123")` | Se **revisa el código HTTP y el prefijo**: `ERR;…` o un 5xx lanzan `ComandaRechazada`/`CocinaNoDisponible`. Nunca se guarda "SISTEMA OCUPADO" como número (D-06). |
| `comandaPos` en el pedido | (interno) | Queda en el registro de integración con el POS; no se expone en la API del cliente ni en la de repartidores. |

**Qué expone hacia ComidaYa.** Solo `PlatoDeCarta` y `NumeroDeComanda`. Ningún controlador, servicio ni pantalla vuelve a ver `;`, `S/N`, la coma decimal ni la palabra `POS`.

**Qué hace cuando el POS está lento o caído.**

| Situación | Carta (consulta) | Comanda (comando) |
|---|---|---|
| POS normal | Responde desde la caché; si venció, la refresca (una consulta por local cada 5 min como máximo, no una por cliente). | Se envía desde el suscriptor `ComandaACocina` (3.3), fuera de la confirmación. |
| POS lento (no responde a tiempo) | *Timeout*; se sirve la **última carta conocida** marcada `desactualizada: true`. El frontend muestra "precios y disponibilidad pueden variar". | *Timeout*: **no se sabe** si llegó, y el POS no reconoce repetidas. No se reintenta: la comanda queda "a confirmar" y se avisa al restaurante y a Operaciones. |
| POS caído (503 / sin conexión) | Igual que lento. Si no hay ninguna carta en caché, error explícito `CartaNoDisponible` (el cliente ve "Pollos Copacabana no está recibiendo pedidos ahora"), no un menú vacío con 200. | Es seguro que no llegó: se reintenta con espera creciente (5 s, 30 s, 2 min, 5 min). Tras 5 intentos el evento va a la **cola de errores**, el pedido queda con la comanda `FALLIDA`, se alerta a Operaciones y se avisa al restaurante por push para que la cargue a mano (ver Riesgos). |
| Al confirmar | La disponibilidad y el precio de los platos del POS se validan **contra la caché** (no contra el POS en línea), lo que cierra D-05 sin volver a poner al POS en el camino crítico. | — |

### 3.2 Plan Strangler

Retiramos el acceso directo al POS desde los **tres lugares** que lo usan (D-01), de a uno, con ComidaYa funcionando en cada paso.

```mermaid
flowchart LR
  subgraph Hoy
    M1[Menú] -- "fetch + split(';')" --> P1[(POS)]
    C1[Carrito] -- "fetch + split(';')" --> P1
    D1[Pedidos] -- "fetch comanda" --> P1
  end
  subgraph Al final
    M2[Menú] --> A[ACL del POS<br>src/integraciones/pos]
    C2[Carrito] --> A
    S[Suscriptor ComandaACocina] --> A
    A --> P2[(POS)]
  end
```

| Fase | Qué se hace | Por qué en este orden | Red de seguridad y vuelta atrás |
|---|---|---|---|
| 0 | **Pruebas de caracterización** por HTTP (caja negra, como en S7): menú de R-03 (nombres, precios, categoría, disponibilidad), agregar `PLT002`, pedido a R-03 con comanda, POS caído (menú `200` vacío, pedido `201` con `"SISTEMA OCUPADO"`), `PUSH_FALLA` (500 con cobro) y la forma de `GET /api/repartidor/pedidos`. Se congela lo que pasa **hoy**, errores incluidos. | Antes de tocar nada hay que saber qué ve el usuario. | `pnpm test:contrato` en verde + las nuevas pruebas en verde. Ningún archivo de `src/` cambia. |
| 1 | Construir la ACL **al lado**: `PosHttpClient`, `TraductorPos`, `CartaPosAcl`, `CocinaPosAcl`, `CacheDeCarta` y los dos puertos. **Nadie la usa todavía.** | Se prueba sola con CSV de ejemplo: coma decimal, `\r\n`, `DISP` desconocido, columna faltante, 503 y *timeout*. | Pruebas unitarias de la ACL. La caracterización no cambia (nadie la usa). |
| 2 | **Consumidor 1 · el menú**: `RestaurantesController.menu()` pide la carta al puerto `CartaDeRestaurante`. Toggle `POS_ACL_MENU`. | Es solo lectura: el menor riesgo. Si algo sale mal, el pedido sigue igual. | La caracterización detecta los **cambios buscados** (`35,5`, `Combo familiar`, categoría real): se actualizan a conciencia con un comentario `// cambio buscado`. El contrato sigue en verde (pide el id `PLT001`, `precio: 28` y el nombre con `/i`). Como el id no cambia, el carrito viejo sigue funcionando entre esta fase y la siguiente. `POS_ACL_MENU=no` vuelve al camino viejo sin desplegar. |
| 3 | **Consumidor 2 · el carrito**: `CarritoController.agregar()` busca el plato en `CartaDeRestaurante` (ya en caché). Toggle `POS_ACL_CARRITO`. | Cambia el precio que se cobra (INC-02 se corrige aquí): va después de ver el menú estable. | Caracterización: `precioUnitario` pasa de `35` a `35.5` (buscado). Consultas al POS por plato agregado: de 1 a 0 (`/_consultas`). `POS_ACL_CARRITO=no` para volver. |
| 4 | **Consumidor 3 · la comanda**: `PedidosService.crear()` deja de llamar al POS; el suscriptor `ComandaACocina` reacciona a `PedidoConfirmado` (3.3) y usa `CocinaDeRestaurante`. Toggle `COMANDA_ASINCRONA`. Se agrega la validación de disponibilidad contra la caché (D-05). | Es el más riesgoso: toca la confirmación y necesita el bus y la bandeja de salida de 3.3. Va último. | Caracterización: el pedido a R-03 ya no tarda lo que tarda el POS; con el POS caído, el pedido se confirma y la comanda queda pendiente de reintento (buscado). La prueba de contrato de la comanda pasa a **esperar** la comanda (ver Riesgos). `COMANDA_ASINCRONA=no` vuelve a la llamada síncrona. |
| 5 | **Quitar lo viejo**: se borran los tres `fetch` y sus `split`, se retiran los toggles (cada uno con fecha de retiro: 2 semanas en producción sin incidentes) y se agrega una **regla de arquitectura** en `pnpm test`: fuera de `src/integraciones/pos/` ningún archivo puede contener `/pos/`, `posLocal` ni `split(';')`. | Ya nadie usa el camino viejo. Un toggle que nunca se borra es deuda. | La regla impide que el acceso directo vuelva. |

**Feature toggles.** Los tres se leen y validan en un solo lugar de configuración (como `CONVALIDADA_CUENTA` en S7): valores `si`/`no`, un valor desconocido no deja arrancar, y el resto del código recibe un booleano. **Desplegar no es activar**: cada fase se despliega apagada, se enciende, y si aparece un problema se apaga sin redesplegar.

### 3.3 Catálogo de eventos

**Qué se pide y qué se avisa al confirmar un pedido.**

| Paso | Tipo | Por qué |
|---|---|---|
| Validar dirección, horario, zona (mapas), mínimo, stock y disponibilidad contra la caché de la carta | **Consulta síncrona** | Sin la respuesta no se puede decidir si el pedido es válido. |
| Elegir repartidor y estimar la llegada (mapas) | **Consulta síncrona** | La respuesta incluye el repartidor y los minutos, y el contrato los exige. Va antes de cobrar: si fallan los mapas, no se cobró nada. |
| Guardar el pedido como `PENDIENTE_DE_PAGO` y apartar repartidor, stock y cupón | **Comando síncrono** | El pedido existe antes de mover dinero: un fallo posterior ya no lo "pierde". Nadie más toma ese repartidor ni ese stock mientras se espera al banco. |
| Cobrar con la pasarela | **Comando síncrono** | "¿Se pudo cobrar?" es necesario para responder al cliente. |
| Marcar `CONFIRMADO` **y** escribir `PedidoConfirmado` en la bandeja de salida, en la misma escritura | **Comando síncrono** | El evento se guarda **dentro del propio pedido**, en `eventosPendientes`: con archivos JSON solo se puede escribir un archivo a la vez. Así no puede quedar uno sin el otro (ver ADR-002). |
| Responder `201` al cliente | — | Termina el camino síncrono. |
| Avisar por push, mandar la comanda al POS, actualizar el seguimiento | **Eventos asíncronos** | El pedido ya ocurrió; que reaccione quien deba. Si uno falla, no tumba al pedido ni a los demás. |

**Diagrama de secuencia del nuevo flujo de confirmación.**

```mermaid
sequenceDiagram
  autonumber
  actor C as Cliente
  participant P as PedidosService
  participant A as CartaPosAcl (Caché)
  participant G as Pasarela QR
  participant B as Bus / Outbox
  participant S1 as ComandaACocina
  participant S2 as AvisoDePedido (Push)
  participant S3 as Seguimiento (SSE)
  participant POS as POS legado

  C->>P: POST /api/pedidos (Idempotency-Key)
  P->>A: cartaDe(restauranteId)
  A-->>P: CartaVigente (desde caché)
  P->>P: Guardar PENDIENTE_DE_PAGO + apartar repartidor/stock/cupón
  P->>G: cobrar(pedidoId, total) [timeout 10s]
  G-->>P: APROBADO
  P->>P: Guardar CONFIRMADO + evento PedidoConfirmado (misma escritura)
  P-->>C: 201 Created (sin esperar POS ni Push)

  par Despacho asíncrono (al menos una vez)
    B->>S1: PedidoConfirmado
    S1->>POS: POST /pos/comanda [timeout 30s]
    POS-->>S1: OK - Comanda 000123
    S1->>P: registrarComanda("000123")
  and
    B->>S2: PedidoConfirmado
    S2-->>S2: Enviar push (si falla: reintenta y descarta)
  and
    B->>S3: PedidoConfirmado
    S3-->>C: event: estado (CONFIRMADO)
  end
```

**Si algo sale mal con el pago.** Cobrar tiene un *timeout* de 10 s.

| Qué pasó | Qué hacemos | Qué ve el cliente |
|---|---|---|
| El banco rechaza el cobro o responde `503` (no cobró) | El pedido pasa a `PAGO_RECHAZADO` y se liberan repartidor, stock y cupón. El carrito se conserva. | `402` "No se pudo cobrar. Puedes intentar de nuevo" |
| El banco no contesta a tiempo, o ComidaYa se cae mientras cobra (**no sabemos** si cobró) | El pedido pasa a `PAGO_POR_VERIFICAR` y se libera al repartidor; el stock y el cupón siguen apartados. Operaciones busca el cobro en el banco por el id del pedido, que va en la glosa. Si existe, se asigna repartidor y el pedido se confirma; si no, pasa a `PAGO_RECHAZADO`. | `202` "Estamos verificando tu pago" |

Nunca se vuelve a cobrar automáticamente: un *timeout* no dice si el cobro ocurrió (Sesión 10). Además, `POST /api/pedidos` acepta el encabezado **`Idempotency-Key`**: si el cliente pulsa "pagar" dos veces por ansiedad (INC-15), recibe la respuesta del primer intento sin volver a crear ni cobrar el pedido.

> **Por qué el repartidor no se asigna por evento.** El contrato exige que la respuesta traiga `repartidorId` y que `REP-1` quede `OCUPADO` enseguida. Como se aparta junto con el pedido guardado y se libera si no hay pago, ya no queda ocupado por un pedido que no existe (D-09). Si no hay repartidores libres, el pedido se confirma sin repartidor, igual que hoy.

**Los eventos del ciclo de vida del pedido.** Se nombran en **pasado** (cuentan algo que ya ocurrió, no ordenan) y llevan los datos que necesitan quienes reaccionan, para que no tengan que volver a leer `pedidos.json`. Todos llevan además `eventoId`, `pedidoId`, `version` del esquema y `ocurridoEn`.

| Evento | Quién lo publica | Quién lo escucha | Qué datos lleva | Qué pasa si un consumidor falla |
|---|---|---|---|---|
| **`PedidoConfirmado`** | Pedidos, al confirmar el cobro | `AvisoDePedido` (push al cliente y al restaurante) · `ComandaACocina` (envía la comanda por la ACL, solo si el local usa POS) · `AvisoAppRepartidores` (*webhook* v1) · `Seguimiento` (SSE) | `restauranteId`, `clienteId`, ítems (`idPlato`, `nombre`, `cantidad`), `totalBs`, `minutosEstimados`, `repartidorId`, nombre del cliente para la comanda | Cada suscriptor tiene su propia cola y reintentos. **Push**: 3 intentos y se descarta con registro (un aviso no vale un pedido). **Comanda**: 5 intentos con espera creciente, solo si es seguro que no llegó; luego cola de errores, comanda `FALLIDA`, alerta a Operaciones y push al restaurante. |
| **`PagoRechazado`** | Pedidos, cuando el banco rechaza el cobro o Operaciones comprueba que no existió | `AvisoDePedido` (al cliente) · `Seguimiento` (cierra la conexión) | motivo | Se reintenta. El cliente ve `PAGO_RECHAZADO` al volver a abrir la pantalla. |
| **`ComandaRecibidaPorCocina`** | Pedidos, cuando `ComandaACocina` le informa que el POS respondió `OK;n` (guarda el número y el evento juntos) | `Seguimiento` | `numeroDeComanda`, `restauranteId` | Se reintenta. Pedidos es idempotente por `pedidoId`: registrar dos veces el mismo número no cambia nada. |
| **`ComandaNoEntregada`** | Pedidos, cuando `ComandaACocina` le informa que agotó los reintentos o que no sabe si llegó | `AlertaOperaciones` · `AvisoDePedido` (al restaurante) | motivo (`CocinaNoDisponible`, `ComandaRechazada`, `ComandaIncierta`), intentos | Si la alerta falla, el evento queda en la cola de errores, que Operaciones revisa en el panel. |
| **`PedidoEnPreparacion`** / **`PedidoListoParaRecoger`** | Pedidos, cuando el restaurante cambia el estado (comando `PATCH …/estado`) | `Seguimiento` · `AvisoDePedido` · `AvisoAppRepartidores` (*webhook* v1 al repartidor asignado, solo `PedidoListoParaRecoger`) | estado nuevo, `minutosEstimados` | El *webhook* reintenta con espera creciente durante 10 min; la app de repartidores igual puede consultar `GET /v1/entregas` (no depende solo del aviso). |
| **`PedidoRecogido`** | Pedidos, cuando el repartidor confirma la recogida (comando de la API v1) | `Seguimiento` · `AvisoDePedido` ("tu pedido va en camino") | `repartidorId`, hora de recogida | Igual que el anterior. Desde aquí `cancelar()` rechaza la cancelación con un solo vocabulario (`EN_CAMINO`), lo que cierra D-14. |
| **`PedidoEntregado`** | Pedidos, cuando el repartidor confirma la entrega | `Calificaciones` (habilita calificar) · `Liquidacion` (proyección de ventas del restaurante) · `Seguimiento` · `AvisoDePedido` | `restauranteId`, `repartidorId`, `subtotal` (para la liquidación), hora | `Liquidacion` es crítica para el negocio: va a la cola de errores tras 5 intentos y Operaciones la reprocesa. Todos son idempotentes por `eventoId`. El repartidor se libera en el mismo comando de entregar, porque el contrato lo espera `DISPONIBLE` enseguida. |
| **`PedidoCancelado`** | Pedidos, al cancelar (cliente u Operaciones) | `Pagos` (reembolso) · `AvisoAppRepartidores` (*webhook* v1) · `Seguimiento` · `AvisoDePedido` (al cliente y al restaurante, que anula la comanda a mano: el POS no tiene anulación) | motivo, quién canceló, `repartidorId`, `pagoId` (solo hacia Pagos) | Va a la cola de errores tras 5 intentos. El repartidor se libera en el mismo comando de cancelar, sin esperar al evento (D-15). El reembolso en sí es de otra lente (INC-13): aquí solo garantizamos que Pagos **se entera**. |

**Cómo se entrega.** Un **bus en el mismo proceso** (como el de Cupo en S8) más una **bandeja de salida** (*transactional outbox*): el evento se guarda dentro del propio pedido (`eventosPendientes`), en la misma escritura que el cambio de estado, y un despachador que corre dentro de la API lo entrega a cada suscriptor, con su propia cola y reintentos. Garantía: **al menos una vez**; por eso cada suscriptor descarta los `eventoId` que ya procesó. Si un suscriptor falla, se registra y los demás siguen: **quien publicó no se entera**.

**Consultas de solo lectura en lugar de leer `pedidos.json`** (CQS, S8). Pedidos pasa a ser el **único dueño** de `pedidos.json` y exporta un puerto de lectura `ConsultaDePedidos` (`deRepartidor(id)`, `entregadosDeRestaurante(id, semana)`, `paraCalificar(id)`). Repartidor, Reportes y Calificaciones lo usan en lugar de leer el archivo, y no pueden escribir pedidos. Un renombre interno se absorbe en un solo lugar (resuelve D-13). `COMISION_PLATAFORMA` sale de `pedidos.service.ts` hacia la configuración de Reportes.

### 3.4 Contratos con otros sistemas

#### API para la app de repartidores (versión 1)

La app de repartidores es de **otra empresa**: ComidaYa es su proveedor. En términos de DDD, publicamos un **servicio abierto** (*Open Host Service*) con un **lenguaje publicado**: un formato propio de la API, independiente de cómo guardamos el pedido.

| Ruta | Qué hace |
|---|---|
| `GET /api/repartidores/v1/entregas` | Las entregas activas del repartidor de la sesión. |
| `POST /api/repartidores/v1/entregas/{id}/recogida` | Confirma la recogida (publica `PedidoRecogido`). Admite `Idempotency-Key`. |
| `POST /api/repartidores/v1/entregas/{id}/entrega` | Confirma la entrega (publica `PedidoEntregado`). Admite `Idempotency-Key`. |
| *Webhook* `POST {url de la empresa}/eventos` | `EntregaAsignada`, `EntregaListaParaRecoger` y `EntregaCancelada`, firmados con HMAC-SHA256 y con reintentos. |

**Ejemplo de respuesta `GET /api/repartidores/v1/entregas`:**

```json
{
  "id": "PED-a08fca7e",
  "estado": "LISTA_PARA_RECOGER",
  "restaurante": { "nombre": "Pizzería Don Tito", "barrio": "Sopocachi", "lat": -16.5103, "lng": -68.1275 },
  "destino": { "calle": "Av. 20 de Octubre 2150", "barrio": "Sopocachi", "lat": -16.5108, "lng": -68.1282 },
  "cliente": { "nombre": "Valeria C.", "telefono": "71234501" },
  "items": [ { "nombre": "Pizza Muzzarella", "cantidad": 2 } ],
  "propinaBs": 5,
  "minutosEstimados": 44
}
```

**Ejemplo de *webhook* enviado a la app externa:**

```http
POST https://app-repartidores.ejemplo/eventos HTTP/1.1
Content-Type: application/json
X-ComidaYa-Event-Id: evt_01JH9X7K2Q
X-ComidaYa-Timestamp: 1766260800
X-ComidaYa-Signature: sha256=3b8f...a91c

{
  "eventoId": "evt_01JH9X7K2Q",
  "tipo": "EntregaListaParaRecoger",
  "version": "1",
  "ocurridoEn": "2026-12-20T20:00:00Z",
  "entregaId": "PED-a08fca7e",
  "repartidorId": "REP-1"
}
```

*(La firma se calcula sobre `${timestamp}.${rawBody}` para evitar ataques de repetición; la empresa rechaza firmas con más de 5 min de antigüedad.)*

**Ejemplo de contrato guiado por el consumidor (`contratos/app-repartidores.v1.json`):**

```json
{
  "consumidor": "app-repartidores",
  "version": "v1",
  "endpoint": "GET /api/repartidores/v1/entregas",
  "camposRequeridos": {
    "id": "string",
    "estado": ["ASIGNADA", "LISTA_PARA_RECOGER", "EN_CAMINO"],
    "restaurante.nombre": "string",
    "destino.calle": "string",
    "cliente.nombre": "string",
    "cliente.telefono": "string",
    "items[].nombre": "string",
    "items[].cantidad": "number",
    "propinaBs": "number"
  }
}
```

| Expone | No expone (y por qué) |
|---|---|
| Lo necesario para recoger y entregar: restaurante, destino, ítems, contacto, propina (es del repartidor), tiempo estimado. | `clienteId`, `pagoId`, `cupon`, `subtotal`, `servicio`, `descuento`, `total` (datos de pago del cliente, D-12), `comandaPos` (dato interno del POS, D-03). |
| El teléfono **solo** mientras la entrega está activa. | Entregas ya cerradas con datos de contacto. |
| Estados públicos propios: `ASIGNADA`, `LISTA_PARA_RECOGER`, `EN_CAMINO`, `ENTREGADA`, `CANCELADA`, traducidos desde los estados internos en un solo `EntregaV1Mapper`. | Los estados internos tal cual (hoy hasta `EN_RUTA`, que no está en ningún lado, D-14). |

**Cómo evoluciona sin romper.**
1. **Versión en la ruta** (`/v1/`), visible y fácil de probar (la opción que usó Cupo en S8).
2. **Dentro de v1 solo se agregan campos**; nunca se renombra ni se quita uno. Le pedimos a la app que ignore los campos que no conoce (*lector tolerante*).
3. Un cambio que rompe es una **v2 en paralelo**: la v1 sigue funcionando al menos 6 meses, responde con los encabezados `Deprecation` y `Sunset`, y el cambio se anuncia en un registro de cambios.
4. **Contrato guiado por el consumidor** (Robinson, S8): la empresa de la app escribe en `contratos/app-repartidores.v1.json` **qué campos usa**; ComidaYa lo verifica en cada build. Si alguien cambia algo que la app usa, el build falla antes de producción. Lo que nadie pide se puede cambiar libremente.
5. La ruta actual `/api/repartidor/*` se trata como **v0**: se mantiene con su forma de hoy mientras la empresa migra a v1 (Strangler otra vez) y se retira en la fecha acordada. Ni v0 ni v1 muestran pedidos con el pago pendiente, por verificar o rechazado.

#### Seguimiento del pedido en tiempo real

| Opción | Gana | Paga | Encaja con ComidaYa |
|---|---|---|---|
| *Polling* cada 3 s (hoy) | Simple. | 20 peticiones/min por cliente aunque nada cambie (INC-20). Hasta 3 s de retraso. | No. |
| *Polling* largo | Menos peticiones vacías. | Conexiones colgadas y reconexión manual; más complejo que SSE para lo mismo. | Parcial. |
| **SSE** (`text/event-stream`) | El servidor **empuja** solo cuando hay un evento. HTTP normal, una conexión por pedido seguido. | Conexiones abiertas en el servidor. La reconexión la hace nuestro frontend (ver la decisión). Con varios servidores necesita un bus compartido. | **Sí**: la comunicación es de un solo sentido (servidor → cliente) y los cambios son pocos (≈ 5 por pedido). |
| WebSocket | Bidireccional, baja latencia. | Protocolo aparte, más infraestructura y estado. | No hace falta: el cliente no le manda nada al servidor durante el seguimiento. |
| Push al celular | Llega con la app cerrada. | Depende de un proveedor que ya falló (INC-07). | Sí, **como complemento**, no como único canal. |

**Decisión.** `GET /api/pedidos/{id}/seguimiento` con **SSE**: el suscriptor `Seguimiento` escucha los eventos del ciclo de vida y los empuja a las conexiones abiertas de ese pedido (verificando que el pedido sea de quien lo pide). El **push** se mantiene para avisar con la app cerrada, y el *polling* queda solo como respaldo si SSE no conecta, cada 30 s y con `ETag`/`304`. Pasamos de ~800 peticiones por pedido a una conexión y unos 5 mensajes.

**Autenticación.** La API usa `authorization: Bearer` y el `EventSource` del navegador no permite enviar esa cabecera. Por eso el frontend lee el flujo con `fetch` y se reconecta por su cuenta; al reconectar recibe primero el estado actual. No ponemos el token en la URL, porque quedaría en los registros del servidor.

### 3.5 Observabilidad, SLI/SLO y alertas

Para evitar fallas silenciosas como las de D-06 y D-09, cada frontera nueva expone métricas mínimas con `pedidoId` y `restauranteId` como contexto de trazabilidad:

| Indicador (SLI) | Objetivo (SLO) | Condición de alerta | Acción esperada |
|---|---|---|---|
| Antigüedad de la última carta buena por local (`pos_carta_antiguedad_seg`) | $\le 5\text{ min}$ (p99) | $> 30\text{ min}$ | Avisar a Operaciones; verificar disponibilidad del POS |
| Latencia de `POST /api/pedidos` (sin POS ni push) | $< 800\text{ ms}$ (p95) | $> 2\text{ s}$ por 5 min | Revisar pasarela QR y proveedor de mapas |
| Tiempo `PedidoConfirmado` → `ComandaRecibidaPorCocina` | $< 15\text{ s}$ (p95) | $> 2\text{ min}$ | Revisar cola del despachador y estado del POS |
| Eventos en `eventosPendientes` con más de 1 min | $0$ en régimen normal | $> 5$ eventos | Verificar que el despachador no esté detenido |
| Eventos en cola de errores (`ComandaNoEntregada`, `Liquidacion`) | $0$ sin atender | $\ge 1$ evento | Alerta inmediata a Operaciones para reproceso o carga manual |
| Pedidos en `PAGO_POR_VERIFICAR` | Resuelto en $< 10\text{ min}$ | $> 10\text{ min}$ | Conciliar contra la pasarela usando el `pedidoId` de la glosa |

### 3.6 Estrategia de pruebas y verificación

| Tipo de prueba | Qué valida | Ejemplo concreto |
|---|---|---|
| **Caracterización** (caja negra) | Congela el comportamiento actual de v0 antes de refactorizar | Menú R-03, carrito `PLT002`, pedido con `PUSH_FALLA=true` |
| **Unitarias de `TraductorPos`** | Reglas puras del legado sin levantar HTTP | Coma decimal (`35,50` → `35.5`), saltos `\r\n`, columna faltante, `ERR;SISTEMA OCUPADO` |
| **Integración de ACL y Outbox** | Resiliencia ante lentitud, caídas y reintentos | Simular *timeout* de 30 s en comanda → `ComandaIncierta`, **sin** reintento automático |
| **Contrato del consumidor** | Compatibilidad con la app externa de repartidores | Verificar en CI que `GET /api/repartidores/v1/entregas` cumple `contratos/app-repartidores.v1.json` |
| **Regla de arquitectura** | Impide regresiones hacia el legado o `pedidos.json` | Fallar `pnpm test` si fuera de `src/integraciones/pos/` aparece `/pos/`, `posLocal` o `split(';')`, o si fuera de `src/pedidos/` se accede a `pedidos.json` |

---

## 4. Decisiones (ADR)

### ADR-001 · Integramos el POS legado con una capa anticorrupción dentro del monolito, con caché de la carta

- **Estado:** Propuesta
- **Atributos de calidad afectados:** modificabilidad, corrección, disponibilidad, rendimiento

**Contexto.** Tres piezas de ComidaYa leen el POS y lo traducen cada una a su manera (D-01, D-04), con traducciones incorrectas (D-02) que dejan pasar el lenguaje del POS hasta el cliente (D-03, INC-02). Lo llaman en cada consulta, de forma síncrona y sin *timeout* (D-07): eso alarga la confirmación (INC-15) y satura el POS (INC-24). Sus errores se tragan en silencio (D-06). El POS no lo controlamos y no lo van a cambiar.

**Opciones consideradas.**
1. **Una función compartida `parsearCartaPos()` en `utils`.** Barata y corrige el precio, pero solo junta código: el resto de ComidaYa sigue recibiendo códigos, mayúsculas y errores del POS, y nada resuelve la latencia.
2. **ACL dentro del monolito con caché de lectura** (puertos `CartaDeRestaurante` y `CocinaDeRestaurante`, adaptadores en `src/integraciones/pos/`, carta en caché 5 min por local y "última conocida" si el POS falla).
3. **Sincronización programada**: un proceso importa la carta de cada POS a `platos.json` cada N minutos y ComidaYa nunca lee el POS en línea.
4. **Un servicio de integración aparte** que exponga la carta ya traducida. Aísla más, pero agrega un despliegue, una red y un equipo que hoy no tenemos, para un solo restaurante con POS.

**Decisión.** Usamos la opción 2. No hacemos la sincronización programada (opción 3) porque consulta el POS de **todos** los locales aunque nadie los esté mirando y mezcla la carta del POS con los platos propios en el mismo archivo; queda registrada como evolución si llegan muchos restaurantes con POS. No creamos un servicio aparte mientras haya un solo tipo de POS.

**Consecuencias.**
- **Gana:** un cambio del POS toca un solo módulo. El cliente ve `Combo familiar · Bs 35,50`. Las consultas al POS bajan de una por vista y por plato agregado a una por local cada 5 min. Con el POS caído, el menú sigue funcionando con la última carta y un aviso.
- **Paga:** más piezas (dos puertos, cinco clases). La carta puede tener hasta 5 min de atraso: un plato que se agotó en la caja puede venderse en ese intervalo. Hay que mantener la tabla de categorías de cada local.
- **Riesgos:** que alguien vuelva a llamar al POS por fuera de la ACL (lo detecta la regla de arquitectura de la fase 5). Que la caché sirva precios viejos por mucho tiempo si el POS cae horas: se detecta con la métrica "minutos desde la última carta buena" por local y una alerta a los 30 min.

### ADR-002 · Al confirmar un pedido, pedimos lo necesario y avisamos lo demás con eventos y bandeja de salida

- **Estado:** Propuesta
- **Atributos de calidad afectados:** disponibilidad, consistencia, modificabilidad, rendimiento

**Contexto.** Hoy la confirmación es una cadena síncrona: cobra, ocupa al repartidor, manda la comanda, avisa por push y recién guarda (D-09). Una falla del push tumba el pedido ya cobrado (D-08, INC-07), el núcleo conoce a todos sus receptores (D-10), una comanda fallida se guarda como si hubiera llegado (D-06) y el cliente solo se entera de los cambios preguntando cada 3 s (D-11, INC-20).

**Opciones consideradas.**
1. **Dejarlo síncrono y envolver el push en `try/catch`.** Arregla INC-07 en una línea, pero el núcleo sigue llamando a todos, la comanda sigue en el camino crítico (INC-15) y el orden cobro→guardar no cambia.
2. **Bus de eventos en el mismo proceso, sin persistencia** (lo de Cupo en S8). Desacopla, pero si la app se cae entre guardar y avisar, el evento se pierde: para el push es aceptable, para la **comanda** de un pedido pagado no.
3. **Bus en el mismo proceso + bandeja de salida**: el evento se guarda dentro del pedido, en la misma escritura, y un despachador lo entrega con reintentos y cola de errores por suscriptor. Orden nuevo: guardar `PENDIENTE_DE_PAGO` (y apartar repartidor, stock y cupón) → cobrar → `CONFIRMADO` + evento → `201`.
4. **Un *broker* externo ya (RabbitMQ o SNS + SQS).** Durabilidad y reintentos listos, pero es infraestructura que operar, y hoy ComidaYa corre en un solo servidor con archivos JSON.

**Decisión.** Usamos la opción 3. Lo síncrono se limita a lo que el cliente necesita para recibir su respuesta (validar, apartar repartidor, guardar, cobrar). Push, comanda, seguimiento, liquidación y calificaciones reaccionan a eventos. Garantía de entrega: **al menos una vez**, con suscriptores idempotentes por `eventoId`. La excepción es la comanda que se queda sin respuesta: no se reintenta, la revisa una persona, porque el POS no reconoce repetidas. El *broker* externo (opción 4) queda para cuando ComidaYa tenga más de un servidor (INC-23): la bandeja de salida es el mismo patrón que después alimentaría a la cola.

**Consecuencias.**
- **Gana:** si el push cae, el pedido responde `201` y no se pierde ningún pedido pagado. La confirmación de Pollos Copacabana deja de esperar al POS. Agregar SMS o avisar a la app de repartidores es agregar un suscriptor, sin tocar el núcleo. El seguimiento por SSE sale de los mismos eventos.
- **Paga:** **consistencia eventual**: durante unos segundos el pedido está `CONFIRMADO` y la comanda todavía no llegó a la cocina. Más difícil de depurar (hay que seguir un `pedidoId` por varios suscriptores). Un mensaje puede llegar dos veces: cada suscriptor tiene que ser idempotente. Hay que operar la cola de errores y revisar los pedidos en `PAGO_POR_VERIFICAR`.
- **Riesgos:** una comanda "a confirmar" que nadie revise (ver Riesgos). Eventos acumulados en la bandeja si el despachador se detiene: se detecta con la métrica "eventos pendientes de más de 1 min".

### ADR-003 · Publicamos una API versionada para la app de repartidores, con formato propio y contrato del consumidor

- **Estado:** Propuesta
- **Atributos de calidad afectados:** interoperabilidad, modificabilidad, confidencialidad

**Contexto.** La app de repartidores recibe el objeto interno del pedido sin versión ni contrato (D-12): cualquier cambio interno la rompe y recibe datos de pago que no necesita (INC-27). Lee estados que solo existen en un módulo (D-14).

**Opciones consideradas.**
1. **Seguir con `/api/repartidor/*` y avisar a la empresa antes de cada cambio.** No escala y depende de que alguien se acuerde.
2. **GraphQL** para que la app pida solo los campos que usa. Flexible, pero más complejidad en el servidor para un solo consumidor con necesidades estables, y los nombres internos seguirían expuestos en el esquema.
3. **REST con versión en la ruta (`/v1/`), DTO propio con estados públicos y contrato guiado por el consumidor** verificado en cada build.

**Decisión.** Usamos la opción 3. La ruta actual queda como v0 y se retira cuando la empresa termine de migrar.

**Consecuencias.**
- **Gana:** podemos cambiar el modelo interno del pedido sin romper la app; el build avisa antes de producción si tocamos algo que la app usa; los datos de pago dejan de salir de ComidaYa.
- **Paga:** dos versiones vivas durante la migración y un *mapper* que mantener. La empresa tiene que escribir y actualizar su contrato.
- **Riesgos:** el contrato solo protege lo que la empresa declaró; un campo que usen sin declararlo no tiene red. Se mitiga revisando el contrato con ellos en cada versión.

---

## 5. Diagrama C4

### 5.1 Contexto (nivel 1)

```mermaid
C4Context
  title ComidaYa · Contexto (propuesta)
  Person(cliente, "Cliente", "Pide comida y sigue su pedido")
  Person(operaciones, "Operaciones", "Supervisa pedidos y liquida a los restaurantes")
  Person(restaurante, "Restaurante", "Recibe pedidos y los prepara")
  System_Ext(mapas, "Proveedor de mapas", "Distancia y tiempo por calle")
  System(comidaya, "ComidaYa", "Plataforma de pedidos a domicilio")
  System_Ext(pasarela, "Pasarela de pago QR", "Cobra al cliente")
  System_Ext(push, "Servicio de notificaciones push", "Avisos al celular")
  System_Ext(appRep, "App de repartidores", "La desarrolla otra empresa")
  System_Ext(pos, "POS legado", "Carta y cocina de los locales grandes. CSV con ';'")
  Person(repartidor, "Repartidor", "Recoge y entrega pedidos")
  Rel(cliente, comidaya, "Pide y sigue su pedido", "HTTPS + SSE")
  Rel(restaurante, comidaya, "Prepara pedidos", "HTTPS")
  Rel(operaciones, comidaya, "Supervisa y liquida", "HTTPS")
  Rel(repartidor, appRep, "Usa")
  Rel(comidaya, pos, "Lee la carta y envía comandas", "HTTP + CSV/texto")
  Rel(comidaya, pasarela, "Cobra", "HTTP + JSON")
  Rel(comidaya, mapas, "Calcula distancias", "HTTP + JSON")
  Rel(comidaya, push, "Envía avisos", "HTTP")
  BiRel(appRep, comidaya, "Consulta y confirma entregas; recibe avisos", "API v1 · Webhook v1")
  UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

| Elemento | Tipo | Relación principal |
|---|---|---|
| Cliente | Persona | Pide comida en ComidaYa y sigue su pedido en tiempo real |
| Restaurante | Persona | Recibe y prepara los pedidos (los grandes, a través de su POS) |
| Repartidor | Persona | Usa la app de repartidores, no ComidaYa directamente |
| Operaciones | Persona | Supervisa pedidos, revisa la cola de errores y liquida |
| ComidaYa | Sistema | El que diseñamos |
| POS legado | Sistema externo | Le da a ComidaYa la carta y recibe las comandas (no lo controlamos) |
| Pasarela de pago QR | Sistema externo | Cobra al cliente |
| Proveedor de mapas | Sistema externo | Calcula distancias y tiempos |
| Servicio push | Sistema externo | Entrega los avisos al celular |
| App de repartidores | Sistema externo | Consume la API v1 de ComidaYa y recibe sus *webhooks* |

### 5.2 Contenedores (nivel 2)

```mermaid
C4Container
  title ComidaYa · Contenedores (propuesta)
  Person(cliente, "Cliente")
  System_Ext(appRep, "App de repartidores")
  System_Ext(pos, "POS legado")
  System_Ext(pasarela, "Pasarela QR")
  System_Ext(mapas, "Proveedor de mapas")
  System_Ext(push, "Servicio push")
  System_Boundary(b, "ComidaYa") {
    Container(web, "Frontend web", "HTML + JavaScript", "Menú, carrito, pedido y seguimiento por SSE")
    Container(api, "API", "NestJS 11", "Pedidos, ACL del POS, bus y despachador de eventos, API v1 de repartidores")
    ContainerDb(datos, "Datos", "Archivos JSON", "Pedidos con sus eventos pendientes, cola de errores, pagos, carritos, usuarios, restaurantes")
    Boundary(copia, "Copia de la carta") {
      ContainerDb(cache, "Caché de cartas", "Memoria + archivo", "Última carta traducida de cada local con POS")
    }
  }
  Rel(cliente, web, "Usa", "HTTPS")
  Rel(web, api, "Llama y se suscribe al seguimiento", "HTTP + JSON · SSE")
  Rel(api, datos, "Lee y escribe", "fs")
  Rel(api, cache, "Lee la carta", "memoria")
  Rel(api, pos, "Carta y comandas", "HTTP + CSV/texto")
  Rel(api, push, "Envía avisos", "HTTP")
  Rel(api, pasarela, "Cobra", "HTTP + JSON")
  Rel(api, mapas, "Distancias", "HTTP + JSON")
  BiRel(appRep, api, "Entregas y avisos", "HTTPS · /v1, webhook HMAC")
  UpdateLayoutConfig($c4ShapeInRow="6", $c4BoundaryInRow="1")
```

| Contenedor | Tecnología | Responsabilidad | Se comunica con (protocolo) |
|---|---|---|---|
| Frontend web | HTML + JavaScript | Pantallas del cliente; seguimiento por SSE con *polling* de respaldo | API (HTTP + JSON, SSE) |
| API | NestJS 11 | Comandos y consultas síncronos, ACL del POS, publicación y despacho de eventos, API v1 de repartidores | Datos (fs), Caché, POS (HTTP + CSV/texto), Pasarela y Mapas (HTTP + JSON), Push (HTTP), App de repartidores (*webhook*) |
| Datos | Archivos JSON | Pedidos con sus eventos pendientes, cola de errores, pagos, carritos, usuarios y restaurantes (Pedidos es el único dueño de `pedidos.json`) | API |
| Caché de cartas | Memoria + archivo | Última carta traducida por local, con su fecha | API |

El despachador de eventos **no** es un contenedor, porque corre dentro de la API: aparece en el nivel 3, en `BusDeEventos + BandejaDeSalida`.

### 5.3 Componentes (nivel 3) de la zona del reto

```mermaid
C4Component
  title ComidaYa · Componentes de la integración con el POS y la comunicación del pedido
  System_Ext(appRep, "App de repartidores")
  Container_Boundary(api, "API") {
    Boundary(g1, "Suscriptores y API para terceros") {
      Component(subLiq, "Liquidacion / Calificaciones", "Suscriptores", "Reaccionan a PedidoEntregado")
      Component(apiV1, "RepartidoresV1Controller + EntregaV1Mapper", "API versionada", "Formato propio y estados públicos")
      Component(subApp, "AvisoAppRepartidores", "Suscriptor", "Webhook firmado a la otra empresa")
      Component(subAviso, "AvisoDePedido", "Suscriptor", "Push al cliente y al restaurante")
      Component(subSeg, "Seguimiento", "Suscriptor + SSE", "Empuja los cambios de estado al cliente")
    }
    Boundary(g2, "Pedidos y eventos") {
      Component(consulta, "ConsultaDePedidos", "Puerto de lectura", "Lo único que otros módulos ven de los pedidos")
      Component(pedidos, "PedidosService", "Servicio de aplicación", "Comando ConfirmarPedido: validar, guardar, cobrar, publicar")
      Component(bus, "BusDeEventos + BandejaDeSalida", "Publicador", "Guarda y despacha eventos del pedido")
    }
    Boundary(g3, "Quienes necesitan el POS y sus puertos") {
      Component(menu, "RestaurantesController / CarritoController", "Nest controllers", "Menú y carrito")
      Component(puertoCarta, "CartaDeRestaurante", "Puerto (consulta)", "cartaDe(restauranteId)")
      Component(subComanda, "ComandaACocina", "Suscriptor", "PedidoConfirmado → comanda al POS")
      Component(puertoCocina, "CocinaDeRestaurante", "Puerto (comando)", "enviarComanda(pedido)")
    }
    Boundary(g4, "ACL del POS · src/integraciones/pos") {
      Component(aclCarta, "CartaPosAcl", "Adaptador ACL", "Carta del POS en el lenguaje de ComidaYa, con caché")
      Component(traductor, "TraductorPos", "Funciones puras", "Columnas, coma decimal, S/N, nombres, categorías")
      Component(aclCocina, "CocinaPosAcl", "Adaptador ACL", "Arma la comanda y traduce OK/ERR")
    }
    Boundary(g5, "Transporte de la ACL") {
      Component(cliente, "PosHttpClient", "Cliente HTTP", "Transporte con timeout: 2 s carta, 30 s comanda")
    }
  }
  System_Boundary(ext, "Sistema externo") {
    System_Ext(pos, "POS legado")
  }
  Rel(menu, puertoCarta, "Usa")
  Rel(pedidos, puertoCarta, "Valida disponibilidad y precio")
  Rel(pedidos, bus, "Publica PedidoConfirmado, …")
  Rel(aclCarta, puertoCarta, "Implementa")
  Rel(aclCocina, puertoCocina, "Implementa")
  Rel(aclCarta, traductor, "Usa")
  Rel(aclCocina, traductor, "Usa")
  Rel(aclCarta, cliente, "Usa")
  Rel(aclCocina, cliente, "Usa")
  Rel(cliente, pos, "GET /pos/carta · POST /pos/comanda", "HTTP")
  Rel(bus, subComanda, "Entrega")
  Rel(bus, subAviso, "Entrega")
  Rel(bus, subSeg, "Entrega")
  Rel(bus, subApp, "Entrega")
  Rel(bus, subLiq, "Entrega")
  Rel(subComanda, pedidos, "Informa el resultado")
  Rel(subApp, appRep, "Avisa", "Webhook")
  Rel(subComanda, puertoCocina, "Usa")
  Rel(subLiq, consulta, "Lee")
  Rel(apiV1, consulta, "Lee")
  Rel(apiV1, pedidos, "Recoger, entregar")
  Rel(appRep, apiV1, "GET /v1/entregas", "HTTPS")
  UpdateLayoutConfig($c4ShapeInRow="5", $c4BoundaryInRow="1")
```

| Componente | Responsabilidad | Depende de |
|---|---|---|
| `RestaurantesController` / `CarritoController` | Mostrar el menú y agregar platos | `CartaDeRestaurante` |
| `PedidosService` | Ejecutar el comando de confirmar: validar, guardar, cobrar y publicar | `CartaDeRestaurante`, Pagos, `BusDeEventos` |
| `CartaDeRestaurante` | Contrato de lectura de la carta, en el lenguaje de ComidaYa | — |
| `CocinaDeRestaurante` | Contrato para enviar una comanda | — |
| `CartaPosAcl` | Traer la carta del POS, traducirla y guardarla en caché | `TraductorPos`, `PosHttpClient`, caché |
| `CocinaPosAcl` | Armar la comanda y traducir la respuesta del POS | `TraductorPos`, `PosHttpClient` |
| `TraductorPos` | Todas las reglas de traducción del POS | — |
| `PosHttpClient` | Hablar HTTP con el POS con *timeout* | POS legado |
| `BusDeEventos` + `BandejaDeSalida` | Guardar los eventos con el pedido y entregarlos con reintentos | Datos (fs) |
| `ComandaACocina` | Enviar la comanda cuando se confirma un pedido de un local con POS e informar el resultado | `CocinaDeRestaurante`, `PedidosService` |
| `AvisoDePedido` | Avisar por push en cada evento relevante | Servicio push |
| `Seguimiento` | Empujar los cambios de estado por SSE | — |
| `AvisoAppRepartidores` | Avisar a la otra empresa las entregas asignadas, listas y canceladas | App de repartidores |
| `Liquidacion` / `Calificaciones` | Reaccionar a las entregas | `ConsultaDePedidos` |
| `ConsultaDePedidos` | Puerto de solo lectura sobre los pedidos (Pedidos es el único que escribe) | Datos (fs) |
| `RepartidoresV1Controller` + `EntregaV1Mapper` | API versionada para la app externa | `ConsultaDePedidos`, `PedidosService` (que es quien publica) |

---

## 6. Riesgos y trade-offs

| Riesgo o trade-off | Probabilidad / impacto | Cómo se mitiga o cómo se detectaría |
|---|---|---|
| **Consistencia eventual en la cocina:** el pedido queda `CONFIRMADO` y pagado mientras la comanda todavía no llegó al POS. Si el POS está caído un buen rato, el cliente espera un pedido que nadie está cocinando. | Media / alto | Reintentos con espera creciente; a los 5 intentos, comanda `FALLIDA`, alerta a Operaciones y push al restaurante para cargarla a mano. El seguimiento muestra "esperando a la cocina". Métrica: tiempo entre `PedidoConfirmado` y `ComandaRecibidaPorCocina`. |
| **Comandas duplicadas:** el POS no es idempotente. Si un envío da *timeout* pero el POS sí la recibió, el reintento la duplica en la cocina. | Media / medio | Reintentar automáticamente solo ante errores que aseguran que no se procesó (503 `ERR;SISTEMA OCUPADO`). Ante un *timeout* (30 s), no reintentar: marcar "a confirmar" y avisar al restaurante y a Operaciones. La comanda lleva el id del pedido, así la cocina reconoce una repetida. Se detecta comparando comandas por `pedidoId` en el POS. |
| **Precios y disponibilidad de la caché desactualizados** hasta 5 min (o más si el POS cae): se puede vender un plato agotado o con un precio viejo. | Media / bajo | TTL corto, aviso "pueden variar" cuando la carta está desactualizada, alerta si una carta tiene más de 30 min. El restaurante rechaza la comanda si no tiene el plato (`ComandaRechazada`). |
| **Cambia el contrato visible:** el menú de Pollos Copacabana pasa a `Combo familiar · 35,5`, con categoría real, y la respuesta del pedido deja de traer `comandaPos`. Además, dos pruebas de contrato miran **inmediatamente** después del `201`: la que busca la comanda en el POS y la que busca los avisos en `notificaciones.log`. El id `PLT001` y el repartidor en la respuesta no cambian. | Alta / medio | Son cambios buscados: se anotan en la caracterización a conciencia. Las dos pruebas se ajustan para **esperar** unos segundos (consistencia eventual). Lo explicamos aquí como pide el `README`. Mientras tanto, `COMANDA_ASINCRONA=no` mantiene el comportamiento viejo. |
| **Pago por verificar que nadie revisa:** el stock y el cupón siguen apartados y el cliente no sabe si pagó. | Baja / alto | Alerta a Operaciones si un pedido lleva más de 10 min en `PAGO_POR_VERIFICAR`. El cliente recibe el resultado por push. |
| **Los archivos JSON no tienen transacciones:** pedido, stock y repartidor están en archivos distintos, y una caída entre dos escrituras los deja desiguales. | Media / alto | El pedido manda: al arrancar, una tarea compara y completa lo que falte. La solución de fondo es una base de datos, que no es de nuestra lente. |
| **Dos versiones de la API de repartidores** viven en paralelo y la empresa debe escribir su contrato. Un campo que usen sin declararlo no tiene red. | Media / medio | Fecha de retiro de v0 acordada por escrito; encabezados `Deprecation`/`Sunset`; revisión del contrato con la empresa en cada versión. |
| **Toggles que se quedan:** `POS_ACL_MENU`, `POS_ACL_CARRITO` y `COMANDA_ASINCRONA` son caminos extra que probar. | Media / bajo | Fecha de retiro en cada toggle y prueba de los dos caminos mientras existan. |
| **Fuera de nuestra lente:** con un segundo servidor (INC-23), las conexiones SSE y el bus en memoria solo ven los eventos de su propio proceso. | Alta si escalan / alto | Lo anotamos para el equipo de escalabilidad: el mismo despachador puede publicar a un *broker* (SNS + SQS, Redis) sin cambiar a los suscriptores. |
| **Fuera de nuestra lente:** `GET /api/pedidos/{id}` no verifica que el pedido sea de quien lo pide (INC-10) y `PATCH …/estado` no verifica el rol (INC-22). El endpoint SSE no debe heredar ese problema. | Alta / alto | Nuestro `Seguimiento` verifica el dueño del pedido antes de abrir el *stream*. El resto lo debe resolver el equipo de seguridad. |
| **Fuera de nuestra lente:** el reembolso al cancelar no existe (INC-13). Nuestro `PedidoCancelado` garantiza que Pagos se entere, pero no que devuelva el dinero. | Alta / alto | Coordinar con quien tenga Pagos: el suscriptor de reembolso se engancha al evento sin tocar Pedidos. |

---

## 7. Fuentes

- Guías de la **Sesión 7**: *Tests de caracterización*, *Capa anticorrupción*, *Strangler Fig*, *Monolito modular* y *Feature toggles* (`arquitectura-software/sesion-07/docs/`).
- Guía y diapositivas de la **Sesión 8**: *Comunicación entre módulos* (síncrono y asíncrono, evento de dominio, bus y suscriptor, evento y cola, CQS, versionado, contratos guiados por el consumidor).
- Diapositivas de la **Sesión 10** (14 a 16): *timeout*, qué es seguro reintentar y pago pendiente (3.1 y 3.3).
- [MDN · EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource/EventSource): su constructor no ofrece cómo enviar cabeceras (3.4).
- Eric Evans, *Domain-Driven Design* (2003), cap. 14: *Anticorruption Layer*, *Open Host Service*, *Published Language*.
- Michael Feathers, *Working Effectively with Legacy Code* (2004): pruebas de caracterización.
- Martin Fowler, "StranglerFigApplication" (2004) y "What do you mean by Event-Driven?" (2017), martinfowler.com.
- Pete Hodgson, "Feature Toggles (aka Feature Flags)" (2017), martinfowler.com.
- Sam Newman, *Building Microservices* (2.ª ed.), cap. 4 y 5: estilos de comunicación y evolución de interfaces.
- Ian Robinson, "Consumer-Driven Contracts: A Service Evolution Pattern" (2006).
- Chris Richardson, patrón *Transactional Outbox* (microservices.io).
- Gregor Hohpe y Bobby Woolf, *Enterprise Integration Patterns* (2003): *Idempotent Receiver*, *Dead Letter Channel*.
- **Uso de IA:** usamos un asistente (Claude, de Anthropic) para recorrer el código de la zona, ejecutar las reproducciones con el arnés de pruebas (`test/ayudas/entorno.ts`), ordenar las opciones de los ADR y proponer la redacción. Posteriormente se amplió el documento (versión 2.0) con Gemini para agregar resumen ejecutivo, diagrama de secuencia, ejemplos de contratos/webhooks, observabilidad (SLI/SLO) y matriz de pruebas. **Verificamos nosotros** cada evidencia abriendo el archivo en la línea citada del v0 y repetimos las peticiones de la sección 2 con `pnpm simuladores` y `pnpm start`.
