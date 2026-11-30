# Entrega 003 — Modelado del Actor `Comprador` (Máquina Expendedora)

- **Autor:** Emilio Muciño Segura
- **Asignatura:** Ingeniería del Software I (`26-27-idsw1`)
- **Rama de trabajo:** `entrega-003`
- **Actor modelado:** `Comprador`

---

## 1. Índice de navegación y ficheros

| Diagrama / Documento | Código fuente PlantUML | Imagen renderizada | Alcance |
| :--- | :--- | :--- | :--- |
| **Vista General — Comprador** | [`contexto/DiagramaContexto_Comprador.puml`](contexto/DiagramaContexto_Comprador.puml) | [`Imagenes/DiagramaContexto_Comprador.png`](Imagenes/DiagramaContexto_Comprador.png) | Ciclo completo de interacción, dispensación e incidencias |
| **Seleccionar Producto** | [`contexto/DiagramaContexto_SeleccionarProducto.puml`](contexto/DiagramaContexto_SeleccionarProducto.puml) | [`Imagenes/DiagramaContexto_SeleccionarProducto.png`](Imagenes/DiagramaContexto_SeleccionarProducto.png) | Validación de código/stock, reserva temporal y retorno a reposo |
| **Pagar con Monedas** | [`contexto/DiagramaContexto_PagarConMonedas.puml`](contexto/DiagramaContexto_PagarConMonedas.puml) | [`Imagenes/DiagramaContexto_PagarConMonedas.png`](Imagenes/DiagramaContexto_PagarConMonedas.png) | Aceptación de monedas, acumulación de saldo y control de cambio |
| **Cancelar Compra** | [`contexto/DiagramaContexto_CancelarCompra.puml`](contexto/DiagramaContexto_CancelarCompra.puml) | [`Imagenes/DiagramaContexto_CancelarCompra.png`](Imagenes/DiagramaContexto_CancelarCompra.png) | Anulación de reserva, devolución de saldo y fallo físico |

---

## 2. Arquitectura del modelo y estados base

El comportamiento del actor **`Comprador`** frente al **`Sistema`** se organiza en torno a cuatro estados principales que delimitan el ciclo de vida de la transacción:

- **`REPOSO`**: Estado inicial y de espera sin reserva activa ni compra en curso. Desde aquí puede iniciarse la selección de producto.
- **`COMPRA_PENDIENTE`**: El producto seleccionado cuenta con disponibilidad y queda reservado temporalmente. Permite insertar monedas para pagar o solicitar la cancelación de la operación.
- **`PAGO_COMPLETO`**: El saldo acumulado cubre el precio del producto y se ha verificado que el sistema puede atender el cambio si el importe supera el precio. Habilita la dispensación física.
- **`PRODUCTO_DISPENSADO`**: El mecanismo de entrega ha accionado el producto y el sistema aguarda a que el comprador lo retire para cerrar el ciclo y volver a `REPOSO`.

---

## 3. Detalle de los diagramas

### 3.1. Vista General — Comprador

- **Ficheros:** [`contexto/DiagramaContexto_Comprador.puml`](contexto/DiagramaContexto_Comprador.puml) · [`Imagenes/DiagramaContexto_Comprador.png`](Imagenes/DiagramaContexto_Comprador.png)

![Vista General - Comprador](Imagenes/DiagramaContexto_Comprador.png)

Integra en un único panorama los estados base (`REPOSO`, `COMPRA_PENDIENTE`, `PAGO_COMPLETO` y `PRODUCTO_DISPENSADO`) con los tres estados compuestos de operación (`seleccionarProducto()`, `pagarConMonedas()` y `cancelarCompra()`). Incluye el paso posterior al pago hacia la dispensación, la retirada del producto por parte del comprador y el tratamiento de fallos físicos (dispensación y devolución de monedas).

---

### 3.2. Operación `seleccionarProducto()`

- **Ficheros:** [`contexto/DiagramaContexto_SeleccionarProducto.puml`](contexto/DiagramaContexto_SeleccionarProducto.puml) · [`Imagenes/DiagramaContexto_SeleccionarProducto.png`](Imagenes/DiagramaContexto_SeleccionarProducto.png)

![Seleccionar Productos - Comprador](Imagenes/DiagramaContexto_SeleccionarProducto.png)

- **Condición de entrada:** Parte desde `REPOSO` cuando no existe una reserva activa y el **`Comprador`** selecciona un producto o introduce su código.
- **Decisión interna (`C_Sel1`):** Evalúa si el código es válido y existe stock disponible (`stock > 0`), resolviendo hacia estados internos cerrados (`Producto disponible` o `Producto no disponible`) con salida a `[*]`.
- **Transiciones resultantes:**
  - Si hay disponibilidad, el **`Sistema`** reserva la unidad, muestra el resumen y pasa a `COMPRA_PENDIENTE`.
  - Si el producto no está disponible o no hay stock, el **`Sistema`** muestra el aviso correspondiente y mantiene el estado `REPOSO`.

---

### 3.3. Operación `pagarConMonedas()`

- **Ficheros:** [`contexto/DiagramaContexto_PagarConMonedas.puml`](contexto/DiagramaContexto_PagarConMonedas.puml) · [`Imagenes/DiagramaContexto_PagarConMonedas.png`](Imagenes/DiagramaContexto_PagarConMonedas.png)

![Pagar con Monedas - Comprador](Imagenes/DiagramaContexto_PagarConMonedas.png)

- **Condición de entrada:** Parte desde `COMPRA_PENDIENTE` cuando el **`Comprador`** inserta una moneda en el monedero.
- **Decisiones internas (`C_Mon1` y `C_Mon2`):**
  1. Valida si la moneda es aceptada (`[moneda válida]` frente a `[moneda no válida]`).
  2. Si es válida, compara el saldo acumulado con el precio del producto y, cuando `saldo > precio`, comprueba la disponibilidad de cambio antes de dar por válido el pago (`[saldo > precio y sin cambio]` frente a `[saldo > precio y cambio disponible]`).
- **Transiciones resultantes:**
  - Si la moneda es rechazada, el pago sigue incompleto (`saldo < precio`) o no hay cambio disponible para el excedente, el **`Sistema`** devuelve la moneda o actualiza el saldo/aviso y permanece en `COMPRA_PENDIENTE`.
  - Si el importe y el cambio quedan validados (`saldo >= precio` con cambio cubierto si aplica), el **`Sistema`** confirma el pago, entrega el cambio correspondiente y avanza a `PAGO_COMPLETO`.

---

### 3.4. Operación `cancelarCompra()`

- **Ficheros:** [`contexto/DiagramaContexto_CancelarCompra.puml`](contexto/DiagramaContexto_CancelarCompra.puml) · [`Imagenes/DiagramaContexto_CancelarCompra.png`](Imagenes/DiagramaContexto_CancelarCompra.png)

![Cancelar Compra - Comprador](Imagenes/DiagramaContexto_CancelarCompra.png)

- **Condición de entrada:** Parte desde `COMPRA_PENDIENTE` (siempre que el producto aún no haya sido dispensado) cuando el **`Comprador`** solicita cancelar la compra.
- **Decisión interna (`C_Can1`):** Diferencia entre ausencia de saldo (`[saldo = 0]`), devolución de monedas correcta (`[saldo > 0 y devolución OK]`) y fallo mecánico/físico durante la devolución (`[saldo > 0 y fallo físico]`), cerrando cada rama interna en `[*]`.
- **Transiciones resultantes:** En todos los casos el **`Sistema`** anula la reserva activa y regresa a `REPOSO`; cuando existía saldo, devuelve las monedas y deja el saldo a `0` o registra la incidencia correspondiente si falla la devolución física.

---

## 4. Supuestos y alcance del modelo

- **Medio de pago modelado:** Aunque las máquinas expendedoras del entorno universitario incorporan lector de tarjeta/contactless, dicho canal suele encontrarse inoperativo en la práctica; por ello, esta entrega modela el flujo de pago en efectivo mediante monedas (`pagarConMonedas()`).
- **Una compra por ciclo:** Cada transacción recorre de forma secuencial la selección, el pago (o cancelación), la dispensación y la retirada del producto antes de volver a `REPOSO`.
- **Incidencias físicas:** Se contemplan explícitamente la falta de cambio antes de cerrar el pago, el fallo al dispensar tras `PAGO_COMPLETO` y el fallo mecánico al devolver monedas.

---

## 5. Convenciones de notación

- **Guardas (`[...]`):** Indican las condiciones lógicas o de estado que deben cumplirse para recorrer una transición.
- **Pseudestados de decisión (`<<choice>>`) y cierre interno (`[*]`):** Representan bifurcaciones condicionales dentro de cada operación compuesta, cerrando cada rama interna hacia `[*]`.
- **Responsabilidades (`<b>Comprador</b>` / `<b>Sistema</b>`):** Las notas diferencian las acciones iniciadas por el usuario frente a las comprobaciones, reservas, devoluciones y registros ejecutados por la máquina.

