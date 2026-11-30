# Detalle de casos de uso (`Comprador`)

## Convenciones de los diagramas de especificación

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

## Resumen de casos de uso detallados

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

## 1. `consultarCatalogo()`

![Especificación de consultarCatalogo()](src/images/RUP/01-requisitos/03-detalle-casos-uso/consultarCatalogo.svg)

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

## 2. `seleccionarProducto()`

![Especificación de seleccionarProducto()](src/images/RUP/01-requisitos/03-detalle-casos-uso/seleccionarProducto.svg)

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

## 3. `pagarEnEfectivo()`

![Especificación de pagarEnEfectivo()](src/images/RUP/01-requisitos/03-detalle-casos-uso/pagarEnEfectivo.svg)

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

## 4. `pagarConTarjeta()`

![Especificación de pagarConTarjeta()](src/images/RUP/01-requisitos/03-detalle-casos-uso/pagarConTarjeta.svg)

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

## 5. `dispensarProducto()`

![Especificación de dispensarProducto()](src/images/RUP/01-requisitos/03-detalle-casos-uso/dispensarProducto.svg)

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

## 6. `devolverCambio()`

![Especificación de devolverCambio()](src/images/RUP/01-requisitos/03-detalle-casos-uso/devolverCambio.svg)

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

## 7. `cancelarCompra()`

![Especificación de cancelarCompra()](src/images/RUP/01-requisitos/03-detalle-casos-uso/cancelarCompra.svg)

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
