# Detalle de comprar()

[Volver al resumen](../README.md)

## Información del caso de uso

El comprador solicita un producto y paga su precio. El sistema es la máquina expendedora completa.

| Campo | Descripción |
| --- | --- |
| Nombre | `comprar()` |
| Actor principal | Comprador. |
| Objetivo | Obtener un producto de comida o bebida. |
| Precondición | Máquina disponible, sin producto seleccionado y con el saldo a cero. |
| Postcondición de éxito | Producto entregado y cambio devuelto, si corresponde. Máquina disponible para otra compra. |
| Postcondición de cancelación | Dinero devuelto, selección borrada y saldo a cero. No se entrega el producto. |

## Diagrama de especificación

El detalle sigue la estructura del ejemplo [iniciarSesion() del profesor](https://github.com/mmasias/pySigHor/blob/main/RUP/00-casos-uso/02-detalle/iniciarSesion/especificacion.puml): la conversación aparece dentro del caso de uso, con las intervenciones en notas sobre las flechas y las condiciones en las salidas de los rombos.

Los recuadros interiores marcan momentos de la conversación; no son otros casos de uso. Las flechas rojas permiten volver a intentarlo cuando el producto no está disponible, falta dinero o se rechaza la tarjeta.

![Especificación de comprar()](imagenes/comprar.svg)

[Ver SVG](imagenes/comprar.svg) · [Fuente PlantUML](diagramasUML/comprar.puml)

## Conversación detallada

### Flujo principal: compra con monedas

| Interviene | Interacción |
| --- | --- |
| Comprador | Solicita comprar. |
| Sistema | Permite introducir el número del producto. |
| Comprador | Introduce el número. |
| Sistema | Si el número es válido y hay producto, muestra el producto, el precio, el saldo y la cantidad pendiente. Permite introducir monedas o pagar con tarjeta. |
| Comprador | Introduce una moneda. |
| Sistema | Si falta dinero, muestra el saldo actualizado y cuánto falta. Permite introducir otra moneda o solicitar la devolución. |
| Comprador | Introduce otra moneda si es necesario. Este intercambio se repite hasta alcanzar el precio. |
| Sistema | Cuando el saldo alcanza o supera el precio, indica que es suficiente, entrega el producto y devuelve el cambio si lo hay. |
| Sistema | Vuelve al estado inicial, sin selección y con el saldo a cero. |

«Solicita comprar» expresa el inicio de la conversación; no supone un botón ni una confirmación adicional. En la máquina, el comprador comienza introduciendo el número del producto.

### Alternativa: pago con tarjeta

Después de conocer el producto y el precio, y sin haber introducido monedas:

| Interviene | Interacción |
| --- | --- |
| Comprador | Presenta la tarjeta. |
| Sistema | Si el pago se acepta, confirma el importe exacto y entrega el producto. No devuelve cambio y vuelve al estado inicial. |
| Sistema | Si el pago se rechaza, muestra el rechazo y permite volver a pagar. No entrega el producto. |

### Alternativa: número incorrecto o producto agotado

El sistema muestra el problema y permite introducir otro número. La conversación vuelve a la selección del producto, antes de pagar.

### Alternativa: devolución del dinero

Mientras el saldo no alcanza el precio:

| Interviene | Interacción |
| --- | --- |
| Comprador | Solicita la devolución del dinero. |
| Sistema | Devuelve todo el saldo acumulado y vuelve al estado inicial: borra la selección y deja el saldo a cero, sin entregar el producto. |

La máquina tiene un botón para esta devolución, pero el detalle describe la solicitud del comprador. Esta acción cancela la compra; para comprar después hay que empezar de nuevo.

La devolución recupera **todo el saldo** antes de completar el pago. El cambio devuelve **solo el sobrante** después de comprar.

## Reglas de la compra

| Regla | Aplicación |
| --- | --- |
| Una unidad por compra | Para obtener otro producto se empieza una nueva compra. |
| Pago con monedas | El saldo debe alcanzar o superar el precio. Se devuelve la diferencia si sobra dinero. |
| Pago con tarjeta | Se cobra el precio exacto del producto. No se devuelve cambio. |
| Un medio de pago | En esta propuesta no se combina el saldo de monedas con el pago con tarjeta. Para cambiar a tarjeta después de introducir monedas, se solicita la devolución y se empieza de nuevo. |
| Volver al principio | Tanto la compra completada como la devolución del saldo dejan la máquina sin selección y con el saldo a cero. |

### Situación pendiente de comprobar: producto no entregado

Si se ha pagado pero el producto no llega a salir, la compra no se considera completada. Se propone que el sistema informe del problema y permita solicitar la devolución del importe pagado.

Este fallo es distinto de cancelar antes de pagar. Habría que comprobar cómo lo resuelve la máquina, especialmente si permite devolver un pago con tarjeta. Por eso el diagrama no da por hecho un reembolso automático ni representa todavía ese recorrido.

## Referencias del detalle

- [iniciarSesion() de pySigHor](https://github.com/mmasias/pySigHor/tree/main/RUP/00-casos-uso/02-detalle/iniciarSesion): estructura de la conversación y del diagrama.
- [Entrega de Ricardo Rubio](https://github.com/ricardorubio1310/26-27-idsw1/blob/7ac7671e46db4a0d2f1b8cdc86c46f266dfd708a/entregas/rubioRicardo/Detallado.md): referencia para explicitar las reglas de compra y considerar el producto no entregado.

La entrega de referencia comienza con saldo disponible. Aquí se mantiene el funcionamiento descrito para nuestra máquina: primero se introduce el número del producto y después se paga. Tampoco se presupone que las monedas introducidas durante un pago con tarjeta se guarden para otra compra.
