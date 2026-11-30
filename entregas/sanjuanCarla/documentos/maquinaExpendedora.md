# Especificación de Casos de Uso: Máquina Expendedora

## 1. Actores del Sistema

* **Cliente (Actor Principal):** Persona que interactúa con la máquina expendedora para consultar el precio/disponibilidad de los artículos y realizar compras.

---

## 2. Casos de Uso

### CU-01: Comprobar precios

* **Actor:** Cliente.
* **Descripción:** El cliente consulta los productos disponibles en la máquina para conocer su código identificador, su precio y si tienen stock antes de decidir una compra.
* **Precondiciones:** La máquina expendedora está encendida y en estado operativo.
* **Flujo Principal:**
  1. El cliente observa los productos a través de la vitrina física o interactúa con la pantalla de consulta.
  2. El sistema muestra el código asignado, el precio y la disponibilidad de cada producto.
  3. El cliente identifica el código y el precio del artículo que le interesa.
* **Flujos Alternativos:**
  * **2a. Producto agotado:** Si un carril no dispone de unidades, el sistema muestra el indicador "Agotado" junto al código y precio correspondiente.
* **Postcondiciones:** El cliente conoce el precio, el código y la disponibilidad del producto.

### CU-02: Comprar producto

* **Actor:** Cliente.
* **Descripción:** El cliente selecciona un producto mediante su código, abona su importe y recoge el artículo dispensado (y el cambio, si procede).
* **Precondiciones:** La máquina está operativa y existen productos con stock disponible.
* **Flujo Principal:**
  1. El cliente introduce el código del producto deseado en el teclado o pantalla.
  2. El sistema verifica que el código sea válido y tenga stock disponible, mostrando el importe a pagar.
  3. El cliente introduce el pago (monedas, billetes o tarjeta/NFC).
  4. El sistema valida que el importe abonado sea suficiente, descuenta una unidad del inventario y activa el mecanismo de dispensación.
  5. Si el cliente pagó en efectivo un importe superior al precio, el sistema devuelve el cambio exacto.
  6. El cliente recoge el producto de la bandeja inferior (y el cambio en el cajetín, si corresponde).
* **Flujos Alternativos:**
  * **2a. Código inválido o sin stock:** El sistema muestra "Código incorrecto" o "Producto agotado" y regresa al estado inicial sin realizar ningún cobro.
  * **3a. Cancelación voluntaria:** El cliente pulsa el botón de cancelar antes de que se dispense el producto; el sistema anula la operación y devuelve el efectivo introducido.
  * **3b. Pago rechazado o cambio insuficiente:** Si el pago con tarjeta es denegado o la máquina no tiene monedas suficientes para devolver cambio, el sistema cancela la transacción y devuelve el dinero ingresado.
  * **4a. Fallo mecánico en la entrega:** Si el sensor óptico detecta que el producto no cayó a la bandeja tras activar el motor, el sistema reembolsa el importe al cliente.
* **Postcondiciones:** El cliente recibe su producto, el stock del artículo disminuye en una unidad y la venta queda registrada.

