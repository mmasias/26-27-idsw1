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
| `consultarCatalogo()` | `Catalogo` | `REPOSO --> REPOSO` |
| `seleccionarProducto()` | `Catalogo` | `REPOSO --> PAGO_COMPLETADO`, `REPOSO --> COMPRA_PENDIENTE` o `REPOSO --> REPOSO` (fallo) |
| `pagarConMonedas()` | `Pago` | `REPOSO --> REPOSO`, `COMPRA_PENDIENTE --> PAGO_COMPLETADO` o `COMPRA_PENDIENTE --> COMPRA_PENDIENTE` |
| `pagarConMetodoElectronico()` | `Pago` | `COMPRA_PENDIENTE --> PAGO_COMPLETADO` (fallo: `COMPRA_PENDIENTE`) |
| `dispensarProducto()` | `Entrega` | `PAGO_COMPLETADO --> REPOSO` o `PAGO_COMPLETADO --> CAMBIO_PENDIENTE` |
| `devolverCambio()` | `Entrega` | `CAMBIO_PENDIENTE --> REPOSO` |
| `cancelarCompra()` | `Pago` | `COMPRA_PENDIENTE --> REPOSO` o `REPOSO --> REPOSO` |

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
| **Objetivo** | Seleccionar un producto disponible por su código, validar el saldo acumulado y habilitar la entrega o la cuota pendiente |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Catalogo` |
| **Transición en contexto** | `REPOSO --> PAGO_COMPLETADO`, `REPOSO --> COMPRA_PENDIENTE` o `REPOSO --> REPOSO` (fallo) |

Valida primero la disponibilidad del producto (`c1`) y a continuación comprueba si el saldo acumulado en monedas ya cubre el precio (`c2`):

- **Saldo suficiente (`saldo >= precio` y cambio disponible)**: reserva el producto y pasa directamente a `PAGO_COMPLETADO` para dispensar sin pedir más monedas.
- **Saldo insuficiente (`saldo < precio`)**: reserva el producto, presenta el saldo acumulado y el importe restante por cubrir, y abre `COMPRA_PENDIENTE` para completar el pago (`pagarConMonedas()`, `pagarConMetodoElectronico()`) o cancelar (`cancelarCompra()`).
- **Fallo (rama roja)**: si el código no existe, el stock es cero, el compartimento está bloqueado o falta cambio exacto para el saldo ya introducido, retorna a `REPOSO` sin reservar el producto.
- **Requisitos no funcionales**: validación y presentación en menos de 1 segundo; la reserva temporal mantiene consistencia del stock mientras dure la sesión.
- **Relación con otros casos de uso**: puede invocarse tras `consultarCatalogo()` o tras acumular monedas con `pagarConMonedas()` desde `REPOSO`.

---

## 3. `pagarConMonedas()`

![Especificación de pagarConMonedas()](src/images/RUP/01-requisitos/03-detalle-casos-uso/pagarConMonedas.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Introducir monedas válidas para acumular saldo antes de elegir producto o cubrir de forma incremental la cuota restante |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Pago` |
| **Transición en contexto** | `REPOSO --> REPOSO`, `COMPRA_PENDIENTE --> PAGO_COMPLETADO` o `COMPRA_PENDIENTE --> COMPRA_PENDIENTE` |

La máquina únicamente admite monedas (no acepta billetes) y permite introducirlas tanto antes como después de elegir producto. Cada moneda válida con `saldo < precio` constituye un avance normal (rama **verde**) que vuelve a `COMPRA_PENDIENTE` mostrando el saldo acumulado y la cuota restante por cubrir (por ejemplo, para un producto de `1,50 €` tras meter `0,50 €`, el sistema solicita los `1,00 €` restantes), permitiendo seguir metiendo monedas, cambiar a pago electrónico o cancelar.

- **Validación en dos niveles (`c1`, `c2`)**: primero se valida la moneda introducida (`c1`); si es válida, `c2` evalúa si hay producto seleccionado, si el saldo acumulado alcanza el precio y si el fondo de cambio cubre la diferencia.
- **Errores (rama roja)**: únicamente se marcan en rojo las monedas no reconocidas/no admitidas o la falta de cambio exacto cuando `saldo > precio` (en cuyo caso se devuelve la última moneda introducida).
- **Requisitos no funcionales**: precisión contable del 100 % y validación de cada moneda en menos de 2 segundos.
- **Relación con otros casos de uso**: desde `REPOSO` acumula saldo antes de `seleccionarProducto()`; desde `COMPRA_PENDIENTE` completa el importe hacia `PAGO_COMPLETADO` (`dispensarProducto()`), pudiendo cancelar en cualquier momento con `cancelarCompra()`.

---

## 4. `pagarConMetodoElectronico()`

![Especificación de pagarConMetodoElectronico()](src/images/RUP/01-requisitos/03-detalle-casos-uso/pagarConMetodoElectronico.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Cubrir el importe exacto del producto seleccionado mediante un método de pago electrónico |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Pago` |
| **Transición en contexto** | `COMPRA_PENDIENTE --> PAGO_COMPLETADO` (self-loop en fallo o rechazo) |

Permite abonar la compra mediante métodos de pago electrónicos (tarjeta contactless/chip, pago móvil o equivalente). No se modela ningún actor pasivo externo para el servicio de autorización financiera: su resultado (autorizado, rechazado o no disponible) se representa como condiciones de guarda en `c2`.

- **Saldo previo en monedas**: si el `Comprador` había introducido monedas previamente antes de elegir pago electrónico, las monedas acumuladas se devuelven íntegramente para no mezclar medios de pago.
- **Sin cargo en error**: lectura fallida, rechazo o indisponibilidad temporal mantienen el estado en `COMPRA_PENDIENTE` sin aplicar cargo alguno.
- **Requisitos no funcionales**: resolución o expiración de la autorización en un máximo de 15 segundos; los datos sensibles del método de pago no se almacenan ni se presentan en claro.
- **Relación con otros casos de uso**: al autorizarse el cargo pasa a `PAGO_COMPLETADO` para ejecutar `dispensarProducto()`, y comparte `COMPRA_PENDIENTE` con `pagarConMonedas()` y `cancelarCompra()`.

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

Se ejecuta desde `PAGO_COMPLETADO` y garantiza la atomicidad entre entrega física, descuento de stock y consolidación del pago.

- **Entrega confirmada (`c1` → `c2`)**:
  - Si el pago fue con método electrónico o con monedas exactas (`saldo = precio`), la transacción finaliza y vuelve a `REPOSO`.
  - Si el pago fue con monedas y `saldo > precio`, pasa a `CAMBIO_PENDIENTE` para ejecutar `devolverCambio()`.
- **Fallo de entrega (rama roja en `c1`)**: si la entrega física no se confirma, la venta no se consolida, no se descuenta stock, se registra una incidencia en el compartimento y se aplica reembolso automático (devolución de monedas o anulación del cargo electrónico), retornando a `REPOSO`.
- **Requisitos no funcionales**: tiempo máximo de entrega de 10 segundos y atomicidad estricta entre confirmación física y cobro.
- **Relación con otros casos de uso**: se ejecuta tras `pagarConMonedas()` o `pagarConMetodoElectronico()`, y da paso a `devolverCambio()` cuando queda cambio pendiente en monedas.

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
- **Relación con otros casos de uso**: se ejecuta tras `dispensarProducto()` y se apoya en la comprobación previa del fondo de cambio realizada por `pagarConMonedas()`.

---

## 7. `cancelarCompra()`

![Especificación de cancelarCompra()](src/images/RUP/01-requisitos/03-detalle-casos-uso/cancelarCompra.svg)

| Atributo | Valor |
| --- | --- |
| **Actor** | `Comprador` |
| **Objetivo** | Anular la compra en curso antes de la entrega, liberar el producto y devolver las monedas acumuladas si existen |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Paquete** | `Pago` |
| **Transición en contexto** | `COMPRA_PENDIENTE --> REPOSO` o `REPOSO --> REPOSO` |

Usa transiciones en **azul** para las cancelaciones explícitas del actor sin error del sistema (tanto con un producto en curso desde `COMPRA_PENDIENTE` como para recuperar monedas ya introducidas en `REPOSO` antes de elegir producto); la rama **roja** queda reservada exclusivamente al fallo físico durante la devolución de las monedas.

- **Sin monedas acumuladas (`c1`)**: si el saldo es cero, se libera la reserva del producto y vuelve directamente a `REPOSO`.
- **Con monedas acumuladas (`c1` → `c2`)**: devuelve el 100 % de las monedas acumuladas antes de retornar a `REPOSO`; si falla la devolución física, registra una incidencia con el importe retenido y avisa al `Comprador`.
- **Requisitos no funcionales**: la cancelación y devolución de monedas deben completarse en menos de 3 segundos.
- **Relación con otros casos de uso**: es invocable desde `COMPRA_PENDIENTE` o desde `REPOSO` (con saldo > 0) y devuelve las monedas acumuladas por `pagarConMonedas()`.
