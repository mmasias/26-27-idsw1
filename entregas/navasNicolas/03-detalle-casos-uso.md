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

- **Excluido de las notas de transición**:
  - Pensamientos o intenciones del actor (*"el comprador decide..."*) — no son programables.
  - Cómputo interno del software (*"calcula"*, *"actualiza tabla"*) — pertenece a análisis/diseño, no a requisitos; las postcondiciones de dominio se expresan en las transiciones de salida.
  - Detalles de interfaz física o gráfica (*"pulsa el botón verde"*, *"pantalla modal"*).

## Resumen de casos de uso detallados

| Caso de uso | Paquete | Transición en contexto |
| --- | --- | --- |
| `consultarCatalogo()` | `Catalogo` | `REPOSO --> REPOSO` o `SALDO_CARGADO --> SALDO_CARGADO` |
| `seleccionarProducto()` | `Catalogo` | `REPOSO --> REPOSO`, `SALDO_CARGADO --> PAGO_COMPLETADO` o `SALDO_CARGADO --> SALDO_CARGADO` |
| `pagarConMonedas()` | `Pago` | `REPOSO --> SALDO_CARGADO` (fallo: `REPOSO`) o `SALDO_CARGADO --> SALDO_CARGADO` |
| `pagarConMetodoElectronico()` | `Pago` | `REPOSO --> SALDO_CARGADO` (fallo: `REPOSO`) o `SALDO_CARGADO --> SALDO_CARGADO` |
| `dispensarProducto()` | `Entrega` | `PAGO_COMPLETADO --> REPOSO` o `PAGO_COMPLETADO --> CAMBIO_PENDIENTE` |
| `devolverCambio()` | `Entrega` | `CAMBIO_PENDIENTE --> REPOSO` |
| `cancelarCompra()` | `Pago` | `SALDO_CARGADO --> REPOSO` |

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
| **Transición en contexto** | `REPOSO --> REPOSO` o `SALDO_CARGADO --> SALDO_CARGADO` |

Operación de solo lectura que no modifica el saldo ni el estado de la máquina, disponible tanto en `REPOSO` como con saldo ya cargado (`SALDO_CARGADO`).

- **Catálogo vacío (rama roja)**: si ningún producto se encuentra activo en la máquina, presenta aviso de catálogo sin productos disponibles y mantiene el estado actual.
- **Requisitos no funcionales**: respuesta en menos de 1 segundo y disponibilidad sincronizada con el stock real de los compartimentos habilitados.
- **Relación con otros casos de uso**: paso previo habitual a `seleccionarProducto()`, `pagarConMonedas()` o `pagarConMetodoElectronico()`.

---

## 2. `seleccionarProducto()`

![Especificación de seleccionarProducto()](src/images/RUP/01-requisitos/03-detalle-casos-uso/seleccionarProducto.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Consultar el precio de un producto por su código antes de cargar saldo o confirmar la compra una vez cargado el saldo o habilitado el pago electrónico |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Catalogo` |
| **Transición en contexto** | `REPOSO --> REPOSO`, `SALDO_CARGADO --> PAGO_COMPLETADO` o `SALDO_CARGADO --> SALDO_CARGADO` |

El comprador introduce el código en dos momentos: **antes de pagar** para conocer el importe y **después de cargar saldo o habilitar el método electrónico** para confirmar la compra y dispensar.

- **Validación de producto (`c1`)**: si el código no existe, el stock es cero o el compartimento está bloqueado (rama roja), avisa del error y mantiene el estado actual (`REPOSO` o `SALDO_CARGADO` conservando el saldo).
- **Validación de saldo (`c2`)**:
  - **Sin saldo cargado (`REPOSO`)**: muestra nombre y precio del producto y vuelve a `REPOSO` **sin reservarlo**; el comprador debe cargar monedas o habilitar el método electrónico y volver a introducir el código.
  - **Con monedas insuficientes (`SALDO_CARGADO`, `saldo < precio`)**: muestra nombre, precio, saldo acumulado y la cuota restante por cubrir, permaneciendo en `SALDO_CARGADO` sin reservar el producto hasta que complete el importe y vuelva a marcar el código.
  - **Con saldo suficiente o pago electrónico habilitado (`SALDO_CARGADO`)**: reserva el producto, confirma el cobro y pasa a `PAGO_COMPLETADO` para dispensar.
  - **Falta de cambio exacto o importe no autorizado (rama roja)**: informa del problema y permanece en `SALDO_CARGADO` conservando el saldo cargado.
- **Requisitos no funcionales**: validación y presentación en menos de 1 segundo.
- **Relación con otros casos de uso**: se combina con `pagarConMonedas()` y `pagarConMetodoElectronico()`, y abre `PAGO_COMPLETADO` para ejecutar `dispensarProducto()`.

---

## 3. `pagarConMonedas()`

![Especificación de pagarConMonedas()](src/images/RUP/01-requisitos/03-detalle-casos-uso/pagarConMonedas.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Introducir monedas válidas para cargar y acumular saldo de forma incremental antes de confirmar el código del producto |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Pago` |
| **Transición en contexto** | `REPOSO --> SALDO_CARGADO` (fallo: `REPOSO`) o `SALDO_CARGADO --> SALDO_CARGADO` |

La máquina únicamente admite monedas (no acepta billetes). Cada moneda válida se suma al saldo acumulado en `SALDO_CARGADO` (por ejemplo, `0,50 €` → `1,00 €` → `1,50 €`); una vez cargado el importe deseado, el comprador debe introducir el código del producto mediante `seleccionarProducto()` para confirmar la compra y dispensar.

- **Moneda no válida (rama roja)**: si la moneda no es reconocida o su denominación no está admitida, se devuelve sin alterar el saldo acumulado.
- **Cambio desde método electrónico previo**: si existía una preautorización electrónica activa en `SALDO_CARGADO`, introducir una moneda válida la anula para no mezclar medios de pago.
- **Requisitos no funcionales**: precisión contable del 100 % y validación de cada moneda en menos de 2 segundos.
- **Relación con otros casos de uso**: carga el saldo necesario para confirmar `seleccionarProducto()`; las monedas acumuladas se pueden recuperar en cualquier momento mediante `cancelarCompra()`.

---

## 4. `pagarConMetodoElectronico()`

![Especificación de pagarConMetodoElectronico()](src/images/RUP/01-requisitos/03-detalle-casos-uso/pagarConMetodoElectronico.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Habilitar mediante preautorización un método de pago electrónico para confirmar a continuación el código del producto |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Pago` |
| **Transición en contexto** | `REPOSO --> SALDO_CARGADO` (fallo: `REPOSO`) o `SALDO_CARGADO --> SALDO_CARGADO` |

Permite habilitar un método de pago electrónico (tarjeta contactless/chip, pago móvil o equivalente) mediante preautorización en `SALDO_CARGADO`, siguiendo el mismo flujo uniforme: tras habilitarlo, el comprador introduce el código del producto en `seleccionarProducto()` para ejecutar el cargo exacto y dispensar. No se modela ningún actor pasivo externo para el servicio de autorización financiera: su resultado se representa como condiciones de guarda en `c2`.

- **Saldo previo en monedas**: si el `Comprador` había introducido monedas antes de habilitar el pago electrónico, las monedas acumuladas se devuelven íntegramente para no mezclar medios de pago.
- **Sin cargo en error (rama roja)**: lectura fallida, rechazo o indisponibilidad temporal mantienen el estado anterior (`REPOSO` o `SALDO_CARGADO` con las monedas previas intactas) sin aplicar cargo alguno.
- **Requisitos no funcionales**: resolución o expiración de la autorización en un máximo de 15 segundos; los datos sensibles del método de pago no se almacenan ni se presentan en claro.
- **Relación con otros casos de uso**: habilita `SALDO_CARGADO` para confirmar `seleccionarProducto()` o anular la preautorización con `cancelarCompra()`.

---

## 5. `dispensarProducto()`

![Especificación de dispensarProducto()](src/images/RUP/01-requisitos/03-detalle-casos-uso/dispensarProducto.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Entregar físicamente el producto adquirido, consolidar la venta y cerrar la entrega |
| **Tipo** | Primario, esencial |
| **Nivel** | Subfunción / cierre de transacción |
| **Paquete** | `Entrega` |
| **Transición en contexto** | `PAGO_COMPLETADO --> REPOSO` o `PAGO_COMPLETADO --> CAMBIO_PENDIENTE` |

Se ejecuta desde `PAGO_COMPLETADO` tras confirmar el código en `seleccionarProducto()` y garantiza la atomicidad entre entrega física, descuento de stock y consolidación del pago.

- **Entrega confirmada (`c1` → `c2`)**:
  - Si el pago fue con método electrónico o con monedas exactas (`saldo = precio`), la transacción finaliza y vuelve a `REPOSO`.
  - Si el pago fue con monedas y `saldo > precio`, pasa a `CAMBIO_PENDIENTE` para ejecutar `devolverCambio()`.
- **Fallo de entrega (rama roja en `c1`)**: si la entrega física no se confirma, la venta no se consolida, no se descuenta stock, se registra una incidencia en el compartimento y se aplica reembolso automático (devolución de monedas o anulación del cargo electrónico), retornando a `REPOSO`.
- **Requisitos no funcionales**: tiempo máximo de entrega de 10 segundos y atomicidad estricta entre confirmación física y cobro.
- **Relación con otros casos de uso**: se ejecuta tras la confirmación en `seleccionarProducto()` y da paso a `devolverCambio()` cuando queda cambio pendiente en monedas.

---

## 6. `devolverCambio()`

![Especificación de devolverCambio()](src/images/RUP/01-requisitos/03-detalle-casos-uso/devolverCambio.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Entregar al comprador en monedas la diferencia entre el saldo introducido y el precio del producto adquirido |
| **Tipo** | Primario, esencial |
| **Nivel** | Subfunción |
| **Paquete** | `Entrega` |
| **Transición en contexto** | `CAMBIO_PENDIENTE --> REPOSO` |

Se ejecuta desde `CAMBIO_PENDIENTE` tras confirmar la entrega del producto cuando el pago fue con monedas y `saldo > precio`.

- **Fallo físico durante la entrega (rama roja)**: si ocurre un atasco o fallo al entregar las monedas de cambio, se registra una incidencia con el importe exacto no entregado y se presentan instrucciones de reclamación al `Comprador`.
- **Requisitos no funcionales**: la suma de las monedas entregadas debe coincidir exactamente con `saldo - precio`.
- **Relación con otros casos de uso**: se ejecuta tras `dispensarProducto()` y se apoya en la comprobación previa del fondo de cambio realizada en `seleccionarProducto()`.

---

## 7. `cancelarCompra()`

![Especificación de cancelarCompra()](src/images/RUP/01-requisitos/03-detalle-casos-uso/cancelarCompra.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Anular la operación antes de confirmar la dispensación, devolviendo las monedas acumuladas o anulando la preautorización electrónica |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Pago` |
| **Transición en contexto** | `SALDO_CARGADO --> REPOSO` |

Usa transiciones en **azul** para las cancelaciones explícitas del actor sin error del sistema; la rama **roja** queda reservada exclusivamente al fallo físico durante la devolución de las monedas.

- **Con pago electrónico habilitado (`c1`)**: anula la preautorización sin aplicar cargo alguno y vuelve a `REPOSO`.
- **Con monedas acumuladas (`c1` → `c2`)**: devuelve el 100 % de las monedas acumuladas antes de retornar a `REPOSO`; si falla la devolución física, registra una incidencia con el importe retenido y avisa al `Comprador`.
- **Requisitos no funcionales**: la cancelación y devolución de monedas deben completarse en menos de 3 segundos.
- **Relación con otros casos de uso**: es invocable desde `SALDO_CARGADO` (abierto por `pagarConMonedas()` o `pagarConMetodoElectronico()`).
