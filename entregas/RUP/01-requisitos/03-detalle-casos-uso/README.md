# Detalle del caso de uso: `comprarProducto()`

[⬅ Volver al inicio](../../../README.md) · [Actores y casos de uso](../01-actores-casos-uso/README.md)

## Especificación

- **Actor:** Comprador.
- **Descripción:** Permite al comprador seleccionar un producto de la máquina expendedora, elegir el método de pago (efectivo o tarjeta), abonar su importe y recoger el producto.
- **Precondiciones:** La máquina está encendida, en estado *En servicio* y cuenta con productos disponibles.

### Flujo principal (Pago en efectivo)

1. El comprador introduce el código del producto deseado en el teclado numérico.
2. El sistema valida que el código exista, verifica que haya stock disponible y muestra el precio en pantalla.
3. El comprador selecciona el método de pago **Efectivo** (ver flujo alternativo **3a** para pago con tarjeta).
4. El comprador introduce las monedas o billetes en la máquina.
5. El sistema valida la autenticidad del efectivo y comprueba que el importe acumulado cubra el precio del producto.
6. El sistema acciona el mecanismo dispensador del carril correspondiente.
7. El sensor de caída detecta que el producto ha pasado y ha llegado a la bandeja de recogida.
8. El sistema hace efectivo el cobro, descuenta una unidad del stock y entrega el vuelto si el importe introducido supera el precio.
9. El comprador recoge el producto y el vuelto; el sistema vuelve al estado de reposo.

### Flujos alternativos y excepciones

- **2a. Código inválido o producto agotado:** El sistema muestra el aviso correspondiente en pantalla y finaliza la operación sin cambios.
- **3a. Pago con tarjeta:**
  1. El comprador selecciona **Tarjeta** como método de pago.
  2. El sistema obliga al comprador a **teclear nuevamente el código del producto** solicitado.
  3. El comprador vuelve a introducir el código y acerca su tarjeta o móvil al lector.
  4. El sistema verifica que la tarjeta cuente con fondos suficientes para cubrir el precio.
  5. El flujo continúa en el paso 6 (dispensación). En el paso 8, tras confirmar la caída, el sistema realiza el cobro definitivo sin entregar vuelto.
- **3a.4a. Fondos insuficientes o tarjeta denegada:** El sistema informa del rechazo, cancela la operación sin dispensar y vuelve al estado de reposo.
- **5a. Moneda falsa o no reconocida:** El sistema rechaza la moneda expulsándola por la bandeja de devolución sin sumarla al saldo y permite seguir introduciendo dinero.
- **5b. Dinero insuficiente (Efectivo):** Si el importe acumulado es menor al precio, el sistema actualiza el saldo restante y espera a que el comprador complete el pago o cancele.
- **5c. Cancelación de compra:** En cualquier momento previo a la dispensación, el comprador solicita cancelar. El sistema aborta la operación, devuelve el efectivo introducido (si aplica) y vuelve al estado de reposo.
- **7a. Fallo de dispensación (el producto no pasa el sensor de caída):** El sistema **no realiza el cobro**, devuelve el importe íntegro (efectivo o tarjeta), marca el carril como *Fuera de servicio* y notifica el error en pantalla.

### Postcondiciones

- **Éxito:** El producto pasa el sensor, el cobro se hace efectivo, el stock disminuye en una unidad y el comprador recibe el producto (y el vuelto si pagó en efectivo).
- **Fallo o cancelación:** El inventario no se modifica y se devuelve el dinero al comprador tanto en efectivo como en tarjeta.

## Diagrama de comportamiento

<div align=center>

|![](../../../images/comprarProducto.svg)|
|-|
|<div align=right><sup>Código fuente: [comprarProducto.puml](comprarProducto.puml)</sup></div>|

</div>

<div align=right><sub>LEYENDA: Verde = flujo principal / éxito · Rojo = error o excepción · Azul = cancelación o espera de saldo. Rombos (`<<choice>>`) = decisiones del sistema · Estados vacíos = decisiones del actor.</sub></div>
