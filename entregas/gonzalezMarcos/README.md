# Marcos González — Ingeniería del Software I

## Reto 003: máquinas expendedoras

La propuesta describe cómo un comprador utiliza las máquinas de comida y bebida de la planta −2 de la universidad. El objetivo es conseguir un producto: introduce su número, la máquina muestra el producto y su precio, el comprador paga y la máquina lo entrega.

El caso de uso del comprador es **`comprar()`**. Introducir el número, pagar y recibir el producto son pasos de esa compra. El pago en efectivo y el pago con tarjeta son dos formas de completar el mismo objetivo, por lo que no los separo en casos de uso distintos. La devolución del saldo y los errores se describen como caminos alternativos.

Mostrar el precio también forma parte de `comprar()`: la máquina lo presenta como respuesta al número introducido por el comprador, antes de pagar.

Al pagar con monedas, la máquina acumula el saldo e indica cuándo se alcanza el precio. El comprador también puede solicitar que le devuelva el dinero introducido antes de completar el pago. Esa devolución cancela la compra: la máquina devuelve las monedas, deja el saldo a cero, borra la selección y vuelve al estado inicial.

## Actores y alcance

| Actor | Papel en el sistema | Alcance de esta entrega |
| --- | --- | --- |
| Comprador | Compra un producto de la máquina. | Se detalla su caso de uso `comprar()`. |
| Reponedor | Repone los productos de la máquina. | Se identifica como actor, pero sus casos de uso quedan fuera de esta propuesta. |

El sistema es la máquina expendedora completa. En esta vista se mantienen los dos roles humanos acordados en clase; no se desglosa la relación con el servicio externo de pagos.

**Aclaración sobre el cambio:** se devuelve cuando el comprador paga en efectivo una cantidad superior al precio. Con tarjeta se cobra el importe exacto.

## Documentación y diagramas

- [Detalle de `comprar()`](docs/comprar.md): conversación entre comprador y máquina, alternativas y reglas de compra.
- [Diagrama de casos de uso del comprador](docs/imagenes/casosDeUso.svg) · [Fuente PlantUML](docs/diagramasUML/casosDeUso.puml).
- [Diagrama de especificación de `comprar()`](docs/imagenes/comprar.svg) · [Fuente PlantUML](docs/diagramasUML/comprar.puml).

![Caso de uso del comprador](docs/imagenes/casosDeUso.svg)

## Referencias

- [iniciarSesion() de pySigHor](https://github.com/mmasias/pySigHor/tree/main/RUP/00-casos-uso/02-detalle/iniciarSesion): conversación dentro del caso de uso y condiciones representadas mediante rombos.
- [Entrega de Ricardo Rubio](https://github.com/ricardorubio1310/26-27-idsw1/blob/7ac7671e46db4a0d2f1b8cdc86c46f266dfd708a/entregas/rubioRicardo/Detallado.md): reglas explícitas de compra y consideración del producto no entregado. Se adaptan al funcionamiento descrito aquí, con selección antes del pago.
