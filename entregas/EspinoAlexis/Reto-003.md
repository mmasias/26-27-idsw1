## **Caso De Uso A Detallar: "COMPRAR"**

* **Actor:** COMPRADOR
* **Objetivo:** Adquirir un producto de la máquina expendedora realizando la consulta, selección, pago y recogida del artículo (y del cambio, si aplica).
* **Precondiciones:** 
  * La máquina expendedora se encuentra encendida, operativa y en estado `MAQUINA_EN_REPOSO`.
  * Existen productos disponibles en el inventario de la máquina.

### **Detalles del caso de uso (Flujo Principal)**

1. **Consultar disponibilidad y precios:** El **COMPRADOR** observa el escaparate o la pantalla de la máquina para verificar el stock físico, el código identificador y el precio del producto deseado.
2. **Seleccionar producto:** El **COMPRADOR** introduce el código del producto mediante el teclado o pantalla táctil. El **Sistema** valida que haya existencias, muestra el importe a pagar en pantalla y habilita la opción de cancelar.
3. **Realizar pago:** El **COMPRADOR** abona el importe correspondiente utilizando un método válido (tarjeta/contactless o monedas/billetes en efectivo). El **Sistema** verifica y aprueba el pago.
4. **Recibir producto:** El **Sistema** acciona el mecanismo dispensador del carril seleccionado y confirma la caída del artículo mediante sensores ópticos. El **COMPRADOR** retira el producto de la bandeja de recogida.
5. **Recibir cambio (Condicional):** Si el pago se realizó en efectivo por un importe superior al precio del producto, el **Sistema** libera las monedas sobrantes en el cajetín de devolución y el **COMPRADOR** recoge su cambio.

### **Flujos Alternativos y Excepciones**

* **FA-01 — Producto agotado o código inválido (en paso 2):**
  * Si el carril seleccionado no tiene existencias o el código no existe, el **Sistema** muestra el mensaje *"Sin existencias"* o *"Código inválido"* y finaliza la operación sin realizar cobros.
* **FA-02 — Cancelar operación (en paso 3):**
  * Antes de que el producto sea dispensado, el **COMPRADOR** pulsa el botón de cancelar. El **Sistema** anula la selección, devuelve el 100 % del efectivo introducido (o aborta la preautorización bancaria) y regresa al estado de reposo.
* **FA-03 — Pago rechazado o moneda no válida (en paso 3):**
  * Si la tarjeta es denegada o la moneda/billete no es reconocido, el **Sistema** muestra un aviso de rechazo, expulsa el efectivo no válido y cancela la operación sin dispensar el producto.
* **FA-04 — Fallo de dispensación / Producto atascado (en paso 4):**
  * Si los sensores detectan que el producto no cayó a la bandeja tras accionar el mecanismo, el **Sistema** anula la venta y devuelve el importe íntegro al **COMPRADOR**.

### **Postcondiciones**

* **Éxito:** El **COMPRADOR** obtiene el producto (y su cambio, si corresponde), el inventario interno descuenta una unidad del artículo vendido y la máquina vuelve a `MAQUINA_EN_REPOSO`.
* **Fallo o Cancelación:** No se descuenta stock del inventario, el **COMPRADOR** conserva o recupera su dinero y la máquina vuelve a `MAQUINA_EN_REPOSO`.

### **Diagrama de Estados (PlantUML)**
### **Diagrama de Estados**

![Diagrama de Estados - Comprar Producto](./Comprar-Producto.svg)

