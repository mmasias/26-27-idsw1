## **Caso De Uso A Detallar: "COMPRAR"**

- **Actor:** COMPRADOR
- **Objetivo:** Adquirir un producto de la máquina expendedora realizando la consulta previa (opcional), selección del método de pago, doble confirmación del producto, pago, verificación de importe y recogida del artículo (y del cambio, si aplica).
- **Precondiciones:** 
  - La máquina expendedora se encuentra encendida, operativa y en estado `MAQUINA_EN_REPOSO`.
  - Existen productos disponibles en el inventario de la máquina.

### **Detalles del caso de uso (Flujo Principal)**

1. **Consultar disponibilidad y precios (Opcional antes del pago):** El **COMPRADOR** observa el escaparate o teclea el código del producto deseado antes de seleccionar un método de pago. El **Sistema** muestra en pantalla los diferentes precios según cada método de pago disponible y permanece en estado `MAQUINA_EN_REPOSO`.
2. **Seleccionar método de pago:** El **COMPRADOR** pulsa el botón del método de pago deseado (efectivo o tarjeta/contactless). El **Sistema** solicita el número del producto deseado.
3. **Seleccionar producto (1.ª vez):** El **COMPRADOR** teclea el número del producto mediante el teclado o pantalla táctil. El **Sistema** valida que el código exista y haya stock físico, muestra el importe a pagar según el método elegido, habilita la opción de cancelar y solicita el pago.
4. **Realizar pago:** El **COMPRADOR** abona el importe correspondiente utilizando el método seleccionado. El **Sistema** verifica y aprueba el pago, y solicita nuevamente el número del producto.
5. **Confirmar producto (2.ª vez) y verificar importe:** El **COMPRADOR** teclea nuevamente el número del producto seleccionado. El **Sistema** verifica que el monto pagado sea exactamente el mismo que el coste del producto seleccionado.
6. **Recibir producto:** Al coincidir los importes, el **Sistema** acciona el mecanismo dispensador del carril seleccionado y confirma la caída del artículo mediante sensores ópticos. El **COMPRADOR** retira el producto de la bandeja de recogida.
7. **Recibir cambio (Condicional):** Si el pago se realizó en efectivo por un importe superior al precio del producto, el **Sistema** libera las monedas sobrantes en el cajetín de devolución y el **COMPRADOR** recoge su cambio.

### **Flujos Alternativos y Excepciones**

- **FA-01 — Producto agotado o código inválido (en paso 3):**
  - Si el carril seleccionado no tiene existencias o el código no existe, el **Sistema** muestra el mensaje *"Sin existencias"* o *"Código inválido"* y finaliza la operación sin realizar cobros.
- **FA-02 — Cancelar operación (en pasos 3, 4 o 5):**
  - Antes de que el producto sea dispensado, el **COMPRADOR** pulsa el botón de cancelar. El **Sistema** anula la operación, devuelve el 100 % del efectivo introducido (o aborta la preautorización bancaria) y regresa al estado `MAQUINA_EN_REPOSO`.
- **FA-03 — Pago rechazado o moneda no válida (en paso 4):**
  - Si la tarjeta es denegada o la moneda/billete no es reconocido, el **Sistema** muestra un aviso de rechazo, expulsa el efectivo no válido y cancela la operación sin dispensar el producto.
- **FA-04 — Importes diferentes (en paso 5):**
  - Si al teclear el producto por segunda vez el monto pagado no coincide con el coste del producto seleccionado, el **Sistema** muestra el mensaje *"Importes diferentes"*, anula la operación y solicita teclear el producto al **COMPRADOR**.
- **FA-05 — Fallo de dispensación / Producto atascado (en paso 6):**
  - Si los sensores detectan que el producto no cayó a la bandeja tras accionar el mecanismo, el **Sistema** anula la venta y devuelve el importe íntegro al **COMPRADOR**.

### **Postcondiciones**

- **Éxito:** El **COMPRADOR** obtiene el producto (y su cambio, si corresponde), el inventario interno descuenta una unidad del artículo vendido y la máquina vuelve a `MAQUINA_EN_REPOSO`.
- **Fallo o Cancelación:** No se descuenta stock del inventario, el **COMPRADOR** conserva o recupera su dinero y la máquina vuelve a `MAQUINA_EN_REPOSO`.

### **Diagrama de Estados**

![Diagrama de Estados - Comprar Producto](./Comprar-Producto.svg)
