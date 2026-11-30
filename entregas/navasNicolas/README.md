# Máquina Expendedora — Especificación de Requisitos (RUP)

Especificación completa de la disciplina de **Requisitos (RUP)** para una **Máquina Expendedora**: el `Comprador` consulta el catálogo, selecciona un producto, paga (en efectivo o con tarjeta), recoge el producto y el cambio o cancela la operación; el `Operador` gestiona la reposición, el catálogo y la caja; y el `Tecnico` realiza tareas de mantenimiento y diagnóstico.

---

## 1. Glosario del dominio

| Término | Definición |
| --- | --- |
| **Producto** | Artículo ofertado con código único, nombre, precio unitario y disponibilidad. |
| **Compartimento** | Ubicación física identificada por un código asignado a un producto con una capacidad máxima. |
| **Stock** | Cantidad de unidades disponibles de un producto en compartimentos habilitados. |
| **Saldo** | Importe en efectivo acumulado por el `Comprador` durante una sesión de compra en curso. |
| **Cambio** | Importe excedente (`saldo - precio`) que se devuelve tras un pago en efectivo superior al precio. |
| **Fondo de cambio** | Reserva de monedas/billetes destinada a cubrir la devolución de cambio. |
| **Estado de servicio** | Situación operativa de la máquina: `EN_SERVICIO`, `MANTENIMIENTO` o `FUERA_DE_SERVICIO`. |
| **Incidencia** | Anomalía física u operativa registrada (fallo de entrega, atasco de cambio o fallo de devolución). |

---

## 2. Actores y casos de uso

### 2.1 Diagramas de actores y casos de uso

#### Comprador

![Actores y casos de uso del Comprador](src/images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoComprador.svg)

#### Operador

![Actores y casos de uso del Operador](src/images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoOperador.svg)

#### Técnico

![Actores y casos de uso del Técnico](src/images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoTecnico.svg)

### 2.2 Diagramas de contexto

Cada diagrama representa los contextos de disponibilidad de casos de uso por actor (qué casos de uso son invocables en cada momento, independientemente de la interfaz física). Cada transición lleva el nombre literal de un caso de uso del catálogo anterior.

#### Contexto del actor `Comprador`

![Diagrama de contexto del Comprador](src/images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)

- **`REPOSO`** es el estado inicial cuando la máquina está en servicio: admite `consultarCatalogo()` (self-loop) y `seleccionarProducto()`, que abre `COMPRA_PENDIENTE` si el código es válido y tiene stock o hace self-loop en `REPOSO` si falla.
- **`COMPRA_PENDIENTE`** habilita `pagarEnEfectivo()`, `pagarConTarjeta()` y `cancelarCompra()`. Cuando el pago aún es parcial, el efectivo no es válido, falta cambio o el pago electrónico es rechazado, el caso de uso permanece en `COMPRA_PENDIENTE` (self-loop explícito).
- **`PAGO_COMPLETADO`** ejecuta `dispensarProducto()` (incluido al completar el pago) y retorna a `REPOSO`, disparando la extensión `devolverCambio()` cuando el pago fue en efectivo y el saldo supera el precio.

#### Contexto del actor `Operador`

![Diagrama de contexto del Operador](src/images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoOperador.svg)

#### Contexto del actor `Tecnico`

![Diagrama de contexto del Técnico](src/images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoTecnico.svg)

### 2.3 Nomenclatura y consideraciones de modelado

- **Nomenclatura (`verboEntidad()`)**:
  - `consultar`, `seleccionar`, `pagar`, `dispensar`, `devolver`, `cancelar` para las operaciones del `Comprador`.
  - `iniciarSesion()` y `cerrarSesion()` para el acceso del personal (`PersonalNoAutenticado` invoca `iniciarSesion()`; los roles `Operador` y `Tecnico` solo existen tras validar credenciales e invocan `cerrarSesion()`).
  - `reponer`, `gestionar`, `cambiar`, `diagnosticar`, `resolver` para reposición y mantenimiento.
- **Sin actores pasivos**: se descartan entidades pasivas como `PasarelaPago`, `Sistema` o `Tiempo`. La autorización de tarjeta se modela como condición de guarda dentro de `pagarConTarjeta()`, y las políticas de expiración o limpieza de sesión como comportamiento interno del sistema.
- **Generalización y relaciones estructurales en `Comprador`**:
  - `pagarEnEfectivo()` y `pagarConTarjeta()` especializan al caso de uso abstracto `realizarPago()`.
  - `pagarEnEfectivo()` y `pagarConTarjeta()` incorporan `dispensarProducto()` mediante `<<include>>` al completarse el pago.
  - `devolverCambio()` extiende a `dispensarProducto()` mediante `<<extend>>` bajo la condición `pago en efectivo y saldo > precio` (punto de extensión: *tras confirmar entrega*).
  - `cancelarCompra()` extiende a `realizarPago()` mediante `<<extend>>` bajo la condición `solicitud de cancelación` (punto de extensión: *durante espera de pago*).
- **Alcance del detalle**: en la sección 4 se detallan los 7 casos de uso concretos del actor `Comprador`.

---

## 3. Priorización de casos de uso

Ordenación multicriterio priorizando en primer lugar los casos de uso de mayor riesgo técnico y contribución arquitectónica.

| Prioridad | Iteración | Caso de uso | Actor | Riesgo | Arquitectura | Dependencias | Valor | Justificación |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Crítica (1)** | Iteración 1 | `seleccionarProducto()` | `Comprador` | Medio | Alto | Base para compra | Muy alto | Abre la sesión de compra, valida código/stock y habilita el pago. |
| **Crítica (1)** | Iteración 1 | `dispensarProducto()` | `Comprador` | Muy alto | Muy alto | Requiere pago cubierto | Muy alto | Mayor riesgo transaccional: garantiza atomicidad entre entrega física, stock y cobro. |
| **Crítica (1)** | Iteración 1 | `pagarEnEfectivo()` | `Comprador` | Alto | Alto | Requiere producto seleccionado | Muy alto | Gestiona validación de efectivo, acumulación de saldo y disponibilidad de cambio. |
| **Crítica (1)** | Iteración 1 | `devolverCambio()` | `Comprador` | Alto | Medio | Extiende a `dispensarProducto()` | Alto | Evita pérdidas de importe cuando el saldo en efectivo supera el precio. |
| **Alta (2)** | Iteración 2 | `pagarConTarjeta()` | `Comprador` | Alto | Alto | Requiere producto seleccionado | Muy alto | Incorpora autorización electrónica, rechazos y manejo de indisponibilidad. |
| **Alta (2)** | Iteración 2 | `cancelarCompra()` | `Comprador` | Medio | Medio | Requiere `COMPRA_PENDIENTE` | Alto | Permite abortar sin cargo y devolver íntegro el saldo en efectivo. |
| **Alta (2)** | Iteración 2 | `consultarCatalogo()` | `Comprador` | Bajo | Medio | Ninguna | Alto | Expone códigos, precios y disponibilidad actualizada. |
| **Alta (2)** | Iteración 2 | `iniciarSesion()` / `cerrarSesion()` | `PersonalNoAutenticado` / `Operador` / `Tecnico` | Medio | Alto | Base de acceso | Alto | Controla el acceso al panel de reposición y mantenimiento. |
| **Alta (2)** | Iteración 2 | `reponerStock()` | `Operador` | Bajo | Medio | Requiere sesión de `Operador` | Muy alto | Mantiene operativo el inventario de la máquina. |
| **Media (3)** | Iteración 3 | `cambiarModoServicio()` | `Tecnico` | Medio | Alto | Requiere sesión de `Tecnico` | Alto | Gestiona transiciones seguras entre servicio y mantenimiento. |
| **Media (3)** | Iteración 3 | `gestionarEfectivo()` | `Operador` | Medio | Medio | Requiere sesión de `Operador` | Alto | Controla recaudación y reposición del fondo de cambio. |
| **Media (3)** | Iteración 3 | `gestionarCatalogo()` | `Operador` | Bajo | Medio | Requiere sesión de `Operador` | Medio | Permite asignar productos y actualizar precios. |
| **Baja (4)** | Iteración 4 | `diagnosticarSistema()` | `Tecnico` | Medio | Bajo | Requiere sesión de `Tecnico` | Medio | Facilita diagnóstico preventivo de averías. |
| **Baja (4)** | Iteración 4 | `resolverIncidencia()` | `Tecnico` | Bajo | Bajo | Requiere sesión de `Tecnico` | Medio | Permite desbloquear compartimentos y cerrar incidencias. |
| **Baja (4)** | Iteración 4 | `consultarRegistros()` | `Operador` | Bajo | Bajo | Requiere sesión de `Operador` | Medio | Resumen de ventas y estado para planificación de reposición. |

---

## 4. Detalle de casos de uso (`Comprador`)

### Convenciones de los diagramas de especificación

- **Color semántico de las transiciones**:
  - **Verde**: camino de éxito.
  - **Rojo**: fallo de precondición, validación o entrega física.
  - **Azul**: cancelación explícita del actor sin error del sistema.
- **Entrada y salida explícitas**: coinciden con los estados y transiciones del diagrama de contexto del `Comprador`.
- **Vocabulario cerrado**:

| Actor | Sistema |
| --- | --- |
| `introduce` | `permite introducir` |
| `solicita introducir` | `permite solicitar` |
| `solicita` | `presenta` / `muestra` / `visualiza` |
| `selecciona` | `presenta selección de` |

### Resumen de casos de uso detallados

| Caso de uso | Paquete | Transición en contexto |
| --- | --- | --- |
| `consultarCatalogo()` | `Catalogo` | `REPOSO --> REPOSO` |
| `seleccionarProducto()` | `Catalogo` | `REPOSO --> COMPRA_PENDIENTE` (fallo: `REPOSO`) |
| `pagarEnEfectivo()` | `Pago` | `COMPRA_PENDIENTE --> PAGO_COMPLETADO` (parcial/fallo: `COMPRA_PENDIENTE`) |
| `pagarConTarjeta()` | `Pago` | `COMPRA_PENDIENTE --> PAGO_COMPLETADO` (fallo: `COMPRA_PENDIENTE`) |
| `dispensarProducto()` | `Entrega` | `PAGO_COMPLETADO --> REPOSO` |
| `devolverCambio()` | `Entrega` | Extensión de `dispensarProducto()` (`PAGO_COMPLETADO --> REPOSO`) |
| `cancelarCompra()` | `Pago` | `COMPRA_PENDIENTE --> REPOSO` |

---

### 4.1 `consultarCatalogo()`

![Especificación de consultarCatalogo()](src/images/RUP/01-requisitos/03-detalle-casos-uso/consultarCatalogo/especificacion.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Visualizar los productos ofertados con su código, nombre, precio y disponibilidad |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Catalogo` |
| **Transición en contexto** | `REPOSO --> REPOSO` |

Operación de solo lectura desde `REPOSO` que no modifica el estado de la máquina ni inicia una sesión de compra.

- **Catálogo vacío (rama roja)**: si ningún producto se encuentra activo en la máquina, presenta aviso de catálogo sin productos disponibles y retorna a `REPOSO`.
- **Requisitos no funcionales**: respuesta en menos de 1 segundo y disponibilidad sincronizada con el stock real de los compartimentos habilitados.
- **Relación con otros casos de uso**: paso previo habitual a `seleccionarProducto()`.

---

### 4.2 `seleccionarProducto()`

![Especificación de seleccionarProducto()](src/images/RUP/01-requisitos/03-detalle-casos-uso/seleccionarProducto/especificacion.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Seleccionar un producto disponible por su código e iniciar una compra en curso |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Catalogo` |
| **Transición en contexto** | `REPOSO --> COMPRA_PENDIENTE` (self-loop `REPOSO --> REPOSO` en fallo) |

Es la puerta de entrada desde `REPOSO` hacia `COMPRA_PENDIENTE`: reserva temporalmente una unidad del producto y habilita las opciones de pago (`pagarEnEfectivo()`, `pagarConTarjeta()`) o cancelación (`cancelarCompra()`).

- **Asimetría de salidas**: si el código no existe, el stock es cero o el compartimento está bloqueado, el caso de uso termina por rama roja y hace self-loop a `REPOSO` sin iniciar sesión de compra.
- **Requisitos no funcionales**: validación y presentación en menos de 1 segundo; la reserva temporal mantiene consistencia del stock mientras dure la sesión.
- **Relación con otros casos de uso**: continúa tras `consultarCatalogo()` y habilita `pagarEnEfectivo()`, `pagarConTarjeta()` y `cancelarCompra()` en `COMPRA_PENDIENTE`.

---

### 4.3 `pagarEnEfectivo()`

![Especificación de pagarEnEfectivo()](src/images/RUP/01-requisitos/03-detalle-casos-uso/pagarEnEfectivo/especificacion.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Cubrir el importe del producto seleccionado introduciendo monedas o billetes válidos |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Pago` |
| **Transición en contexto** | `COMPRA_PENDIENTE --> PAGO_COMPLETADO` (self-loop en saldo parcial o rechazo) |

Especialización de `realizarPago()`. En lugar de incluir bucles internos de reintento, cada introducción que deje el saldo por debajo del precio (o que sea rechazada) sale a `COMPRA_PENDIENTE`, desde donde el `Comprador` puede volver a invocar `pagarEnEfectivo()`, cambiar a `pagarConTarjeta()` o invocar `cancelarCompra()`.

- **Validación en dos niveles (`c1`, `c2`)**: primero se valida la pieza introducida (`c1`); si es válida, se evalúa si el saldo acumulado alcanza el precio y si el fondo de cambio cubre la diferencia (`c2`).
- **Falta de cambio exacto**: si `saldo > precio` pero el fondo de cambio no puede cubrir la diferencia, se devuelve el último efectivo introducido y permanece en `COMPRA_PENDIENTE`.
- **Requisitos no funcionales**: precisión contable del 100 % y validación de cada pieza en menos de 2 segundos.
- **Relación con otros casos de uso**: especializa `realizarPago()`, incluye `dispensarProducto()` al cubrir el importe y puede activar la extensión `devolverCambio()` si `saldo > precio`; si el comprador decide abortar, `cancelarCompra()` devuelve el saldo acumulado.

---

### 4.4 `pagarConTarjeta()`

![Especificación de pagarConTarjeta()](src/images/RUP/01-requisitos/03-detalle-casos-uso/pagarConTarjeta/especificacion.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Cubrir el importe exacto del producto seleccionado mediante pago electrónico |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Pago` |
| **Transición en contexto** | `COMPRA_PENDIENTE --> PAGO_COMPLETADO` (self-loop en fallo o rechazo) |

Especialización de `realizarPago()`. No se modela ningún actor pasivo externo para el servicio de autorización financiera: su resultado (autorizado, rechazado o no disponible) se representa como condiciones de guarda en `c2`.

- **Saldo previo en efectivo**: si el `Comprador` había introducido efectivo parcial antes de elegir pago electrónico, el saldo previo en efectivo se devuelve íntegramente para no mezclar medios de pago.
- **Sin cargo en error**: lectura fallida, rechazo o indisponibilidad temporal mantienen el estado en `COMPRA_PENDIENTE` sin aplicar cargo alguno.
- **Requisitos no funcionales**: resolución o expiración de la autorización en un máximo de 15 segundos; los datos sensibles del medio de pago no se almacenan ni se presentan en claro.
- **Relación con otros casos de uso**: especializa `realizarPago()`, incluye `dispensarProducto()` al autorizarse el cargo y comparte `COMPRA_PENDIENTE` con `cancelarCompra()`.

---

### 4.5 `dispensarProducto()`

![Especificación de dispensarProducto()](src/images/RUP/01-requisitos/03-detalle-casos-uso/dispensarProducto/especificacion.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Entregar físicamente el producto adquirido, consolidar la venta y cerrar la sesión de compra |
| **Tipo** | Primario, esencial (`<<include>>` de `pagarEnEfectivo()` y `pagarConTarjeta()`) |
| **Nivel** | Subfunción / cierre de transacción |
| **Paquete** | `Entrega` |
| **Transición en contexto** | `PAGO_COMPLETADO --> REPOSO` |

Caso de uso incluido automáticamente al entrar en `PAGO_COMPLETADO`. Garantiza la atomicidad entre entrega física, descuento de stock y consolidación del pago.

- **Punto de extensión (*tras confirmar entrega*)**: cuando la entrega física se confirma (`c1`), el pago fue en efectivo y `saldo > precio` (`c2`), se dispara la extensión `devolverCambio()`.
- **Fallo de entrega (rama roja en `c1`)**: si la entrega física no se confirma, la venta no se consolida, no se descuenta stock, se registra una incidencia en el compartimento y se aplica reembolso automático (devolución de efectivo o anulación del cargo electrónico).
- **Requisitos no funcionales**: tiempo máximo de entrega de 10 segundos y atomicidad estricta entre confirmación física y cobro.
- **Relación con otros casos de uso**: incluido por `pagarEnEfectivo()` y `pagarConTarjeta()`; extendido por `devolverCambio()` cuando `saldo > precio`.

---

### 4.6 `devolverCambio()`

![Especificación de devolverCambio()](src/images/RUP/01-requisitos/03-detalle-casos-uso/devolverCambio/especificacion.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Entregar al comprador la diferencia entre el efectivo introducido y el precio del producto adquirido |
| **Tipo** | Primario, esencial (`<<extend>>` de `dispensarProducto()`) |
| **Nivel** | Subfunción |
| **Paquete** | `Entrega` |
| **Transición en contexto** | Extensión en `PAGO_COMPLETADO --> REPOSO` |

Extiende a `dispensarProducto()` en el punto de extensión *tras confirmar entrega* únicamente bajo la condición `pago en efectivo y saldo > precio`. No es invocable de forma aislada; `dispensarProducto()` es completo sin esta extensión cuando el pago es exacto o con tarjeta (`<<extend>>`, no `<<include>>`).

- **Fallo físico durante la entrega (rama roja)**: si ocurre un atasco o fallo al entregar las monedas/billetes, se registra una incidencia con el importe exacto no entregado y se presentan instrucciones de reclamación al `Comprador`.
- **Requisitos no funcionales**: la suma de denominaciones entregadas debe coincidir exactamente con `saldo - precio`.
- **Relación con otros casos de uso**: extiende a `dispensarProducto()` y se apoya en la comprobación previa del fondo de cambio realizada por `pagarEnEfectivo()`.

---

### 4.7 `cancelarCompra()`

![Especificación de cancelarCompra()](src/images/RUP/01-requisitos/03-detalle-casos-uso/cancelarCompra/especificacion.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Anular la compra en curso antes de la entrega, liberar el producto y devolver el saldo en efectivo si existe |
| **Tipo** | Primario, esencial (`<<extend>>` de `realizarPago()`) |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Pago` |
| **Transición en contexto** | `COMPRA_PENDIENTE --> REPOSO` |

Usa transiciones en **azul** para las cancelaciones explícitas del actor sin error del sistema; la rama **roja** queda reservada exclusivamente al fallo físico durante la devolución del efectivo.

- **Sin efectivo acumulado (`c1`)**: si el saldo es cero, se libera la reserva del producto y vuelve directamente a `REPOSO`.
- **Con efectivo acumulado (`c1` → `c2`)**: devuelve el 100 % del saldo acumulado antes de retornar a `REPOSO`; si falla la devolución física, registra una incidencia con el importe retenido y avisa al `Comprador`.
- **Requisitos no funcionales**: la cancelación y devolución del saldo deben completarse en menos de 3 segundos.
- **Relación con otros casos de uso**: extiende a `realizarPago()`, es invocable desde `COMPRA_PENDIENTE` (abierto por `seleccionarProducto()`) y devuelve el saldo acumulado por `pagarEnEfectivo()`.
