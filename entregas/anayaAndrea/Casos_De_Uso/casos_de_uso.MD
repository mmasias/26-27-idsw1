# Especificación de Casos de Uso

[← Volver al índice principal](../README.md)

## Resumen de casos de uso

| Caso de uso | Actor principal | Resumen |
| :--- | :--- | :--- |
| **Comprar producto** | Cliente | Flujo completo para elegir, pagar y recibir un producto. |
| **Consultar catálogo** | Cliente | Visualizar productos, códigos, precios y disponibilidad. |
| **Seleccionar producto** | Cliente | Elegir el código de un producto disponible. |
| **Pagar** | Cliente | Abonar el importe mediante efectivo o tarjeta. |
| **Pagar en efectivo** | Cliente | Introducir monedas o billetes hasta cubrir el precio. |
| **Pagar con tarjeta** | Cliente | Realizar pago sin contacto validado por el sistema bancario. |
| **Cancelar compra** | Cliente / Temporizador | Abortar la operación en curso y recuperar el dinero o liberar la reserva. |
| **Dispensar producto** | Sistema | Entregar físicamente el producto y comprobar su caída mediante sensor. |
| **Devolver cambio** | Sistema | Entregar el dinero sobrante o devolver el saldo tras cancelar. |
| **Reportar incidencia** | Cliente | Notificar un problema (producto atascado, fallo de cambio, etc.). |
| **Reponer productos** | Operador | Rellenar las ranuras y actualizar el stock disponible. |
| **Retirar recaudación** | Operador | Extraer el dinero recaudado y registrar el arqueo. |
| **Recargar cambio** | Operador | Añadir monedas al depósito de cambio. |
| **Configurar catálogo y precios** | Operador | Asignar producto, precio y capacidad a cada ranura. |
| **Consultar estado e inventario** | Operador / Técnico | Revisar stock, estado de caja, alertas y errores activos. |
| **Realizar mantenimiento** | Técnico | Diagnosticar, reparar componentes y devolver la máquina a servicio. |
| **Generar alertas** | Sistema | Notificar stock bajo, falta de cambio o bloqueo por avería. |

---

## Detalle de casos de uso principales

### Comprar producto
* **Actor:** Cliente
* **Precondiciones:** La máquina está operativa y en reposo.
* **Postcondición:** Producto entregado, venta registrada y stock actualizado (o compra cancelada sin pérdida de dinero).
* **Flujo principal:**
  1. La máquina muestra el catálogo con productos, precios y disponibilidad.
  2. El cliente selecciona el método de pago (tarjeta o efectivo) o el código del producto.
  3. La mini pantalla muestra el saldo disponible y el precio.
  4. El cliente realiza el pago (**Pagar en efectivo** o **Pagar con tarjeta**).
  5. Una vez completado el pago, la máquina dispensa el producto (**Dispensar producto**).
  6. El sensor confirma la caída del producto; si es tarjeta se confirma el cobro y si es efectivo se devuelve el cambio (**Devolver cambio**).
  7. El cliente retira el producto y el cambio; la máquina registra la venta, descuenta el stock y vuelve a reposo.
* **Flujos alternativos:**
  * **Producto agotado:** La máquina muestra *«Agotado»* y solicita elegir otro producto.
  * **Cancelar o inactividad:** Si el cliente cancela o pasan 60 segundos sin actividad, se devuelve el saldo o se libera la reserva (**Cancelar compra**).
  * **Atasco al dispensar:** Si el sensor no detecta la caída, se anula el cobro o se devuelve el dinero íntegro, se bloquea la ranura y se genera una alerta.

---

### Consultar catálogo
* **Actor:** Cliente
* **Precondiciones:** Máquina en servicio.
* **Postcondición:** El cliente conoce los productos disponibles y sus precios.
* **Flujo principal:**
  1. El cliente observa el escaparate o pantalla de la máquina.
  2. La máquina muestra cada ranura con su código, precio y disponibilidad.
* **Flujos alternativos:**
  * **Producto sin stock:** Se indica como *«Agotado»* y no permite su selección.

---

### Seleccionar producto
* **Actor:** Cliente
* **Precondiciones:** Máquina en servicio y catálogo visible.
* **Postcondición:** Hay un producto válido seleccionado a la espera de pago.
* **Flujo principal:**
  1. El cliente introduce el código de la ranura (por ejemplo, `B3`).
  2. La máquina comprueba que el código existe y hay stock disponible.
  3. La pantalla muestra el precio del producto y solicita el pago.
* **Flujos alternativos:**
  * **Código no válido o agotado:** Muestra mensaje de aviso y vuelve a esperar selección.
  * **Cambio de selección:** Mientras no se haya dispensado, el cliente puede elegir otro código.

---

### Pagar en efectivo
* **Actor:** Cliente
* **Precondiciones:** Hay un producto seleccionado.
* **Postcondición:** Saldo acumulado igual o superior al precio, o compra cancelada con devolución.
* **Flujo principal:**
  1. La máquina verifica si dispone de cambio suficiente; si no, avisa *«Solo importe exacto»*.
  2. El cliente introduce monedas o billetes.
  3. La máquina valida cada moneda/billete y suma su valor al saldo en pantalla.
  4. Cuando el saldo alcanza o supera el precio, procede a dispensar el producto.
* **Flujos alternativos:**
  * **Moneda o billete no válido:** Lo rechaza, lo devuelve por la ranura de devolución y sigue esperando.
  * **Exceso de saldo:** Tras entregar el producto, ejecuta **Devolver cambio**.
  * **Inactividad o cancelación:** Devuelve el saldo introducido y vuelve a reposo.

---

### Pagar con tarjeta
* **Actor:** Cliente (Secundario: Sistema bancario)
* **Precondiciones:** Hay un producto seleccionado y el lector está operativo.
* **Postcondición:** Pago autorizado y cobrado tras la entrega, o reserva anulada si hay fallo.
* **Flujo principal:**
  1. El cliente acerca la tarjeta o móvil al lector sin contacto.
  2. La máquina comprueba la conexión Wi-Fi y envía la solicitud de autorización por el importe del producto.
  3. El sistema bancario autoriza (reserva) el importe.
  4. La máquina dispensa el producto y, al confirmar la caída, confirma el cobro definitivo.
* **Flujos alternativos:**
  * **Sin conexión Wi-Fi:** Tras agotar el tiempo de espera, avisa del fallo de red y ofrece pagar en efectivo o cancelar.
  * **Tarjeta rechazada:** Muestra aviso y permite probar con otra tarjeta, pagar en efectivo o cancelar.
  * **Fallo al dispensar:** Anula la autorización bancaria para que no se realice ningún cargo.

---

### Dispensar producto y Devolver cambio
* **Actor:** Sistema
* **Precondiciones:** Pago validado (para dispensar) o saldo sobrante / cancelación con saldo (para cambio).
* **Postcondición:** Producto entregado y stock actualizado; cambio entregado y saldo a cero.
* **Flujo principal:**
  1. La máquina activa el mecanismo de la ranura seleccionada.
  2. El sensor óptico detecta la caída del producto en el cajetín.
  3. Se descuenta una unidad del stock y se registra la venta.
  4. Si existe saldo sobrante (`saldo - precio > 0`), calcula la combinación de monedas y las entrega.
* **Flujos alternativos:**
  * **Producto atascado:** Reintenta una vez; si sigue sin caer, devuelve el dinero o anula el cobro de tarjeta, bloquea la ranura y genera alerta.

---

### Operaciones de explotación y mantenimiento
* **Reponer productos (Operador):** Tras autenticarse en modo mantenimiento, el operador rellena las ranuras y actualiza las cantidades sin superar la capacidad máxima.
* **Recargar cambio (Operador):** Introduce monedas por denominación en el depósito para garantizar la devolución de cambio.
* **Retirar recaudación (Operador):** Consulta el importe recaudado esperado, extrae la caja y confirma el arqueo.
* **Configurar catálogo y precios (Operador):** Asigna producto, precio y capacidad a cada ranura.
* **Realizar mantenimiento (Técnico):** Consulta alertas activas, ejecuta pruebas sobre motores, lector y monedero, repara la avería y devuelve la máquina a estado operativo.
