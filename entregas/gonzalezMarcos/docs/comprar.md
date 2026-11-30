# Detalle de comprar()

[Volver al resumen](../README.md)

## Descripción

El comprador indica qué producto quiere y paga su precio. La máquina le entrega el producto y devuelve el cambio si corresponde.

| | |
| --- | --- |
| **Actor** | Comprador. |
| **Objetivo** | Comprar un producto de comida o bebida. |
| **Antes de empezar** | La máquina está disponible, sin producto seleccionado y con el saldo a cero. |
| **Al completar la compra** | La máquina ha entregado el producto y el cambio, si lo hay, y queda disponible para otra compra. |
| **Si se solicita la devolución** | La máquina devuelve el efectivo acumulado, deja el saldo a cero y borra el producto seleccionado. La compra termina y la máquina vuelve al estado inicial. |

## Conversación entre el comprador y la máquina

Este es el recorrido de una compra con monedas que se completa correctamente.

| Comprador | Máquina expendedora |
| --- | --- |
| Introduce el número del producto. | |
| | Muestra el producto y su precio. Permite pagar en efectivo o con tarjeta. |
| Introduce una moneda. | |
| | Suma su importe al saldo y muestra cuánto falta para alcanzar el precio. |
| Introduce más monedas mientras falta dinero. | Actualiza el saldo con cada moneda. |
| | Cuando el saldo alcanza o supera el precio, indica que el importe es suficiente y entrega el producto. |
| | Devuelve el cambio si se ha introducido más dinero del necesario. |
| | Queda disponible para otra compra. |

Si la primera moneda cubre el precio, no hace falta introducir más. Añadir monedas hasta completar el importe es parte normal del pago.

**Con tarjeta:** el comprador presenta la tarjeta. Si se acepta el pago, la máquina cobra el precio exacto y entrega el producto, sin devolver cambio.

## Otras situaciones

| Situación | ¿Qué ocurre? |
| --- | --- |
| El número no existe o el producto está agotado. | La máquina informa del problema y permite introducir otro número. |
| La tarjeta es rechazada. | La máquina informa del rechazo y permite volver a intentar el pago. |
| El comprador solicita la devolución mientras está introduciendo monedas y aún no ha completado el pago. | La máquina devuelve el importe acumulado, deja el saldo a cero y borra la selección. Vuelve al estado inicial sin entregar el producto. |

La máquina dispone de un botón para devolver las monedas. Aquí se describe la acción como «solicitar la devolución». No es lo mismo que recibir el cambio: se recupera todo el saldo acumulado antes de completar el pago.

Solicitar la devolución cancela esta compra. Si el comprador quiere comprar después, tiene que empezar de nuevo introduciendo el número del producto.

## Diagrama de detalle

El diagrama distingue las acciones del comprador (azul) de las respuestas de la máquina (verde). Muestra cómo se acumulan las monedas, el pago con tarjeta y las alternativas de la tabla anterior. La devolución termina la compra y deja la máquina en su estado inicial.

![Detalle de comprar()](modelosUML/comprar.svg)

[Ver SVG](modelosUML/comprar.svg) · [Fuente PlantUML](modelosUML/comprar.puml)
