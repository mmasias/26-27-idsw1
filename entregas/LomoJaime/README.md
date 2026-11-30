# Máquina expendedora: detalle del caso de uso comprar()

Autor: Jaime Lomo
Disciplina: Requisitos (RUP), actividad Detallar casos de uso
Fecha: 30 de noviembre de 2026

## Descripción

La máquina expendedora tiene un único caso de uso para el Comprador: `comprar()`. La entrega recoge el contexto en el que se invoca la compra y la especificación del caso de uso mediante un diagrama de estados.

## Ficha del caso de uso

|Campo|Contenido|
|-|-|
|Caso de uso|comprar()|
|Actor|Comprador|
|Inicio|El Comprador introduce el código de un producto teniendo saldo disponible|
|Finalización con venta|Se entrega el producto. En efectivo se devuelve el cambio; con tarjeta se cobra el saldo|
|Finalización sin venta|No se entrega nada ni se cobra, y el saldo sigue disponible|

## Diagramas

### Contexto de comprar()

Cómo se obtiene el saldo y desde qué estado se invoca la compra.

- Diagrama: [contexto-comprar.svg](Imagenes/contexto-comprar.svg)
- Fuente: [diagramaContextoComprar.puml](Codigo/diagramaContextoComprar.puml)

### Especificación de comprar()

Comprobaciones del Sistema y salidas posibles del caso de uso.

- Diagrama: [comprar-estados.svg](Imagenes/comprar-estados.svg)
- Fuente: [diagramaEstadosComprar.puml](Codigo/diagramaEstadosComprar.puml)

## Comportamiento

|Situación|Respuesta del Sistema|Resultado|
|-|-|-|
|Producto disponible, saldo en efectivo suficiente y cambio disponible|Entrega el producto y devuelve el cambio|Venta|
|Producto disponible y saldo de tarjeta igual al precio|Entrega el producto y cobra el saldo|Venta|
|Código inexistente o producto agotado|Presenta mensaje de producto no disponible|Sin venta|
|Saldo en efectivo inferior al precio|Presenta el importe que falta|Sin venta|
|Saldo de tarjeta distinto del precio|Indica que debe elegirse un producto de ese precio|Sin venta|
|Saldo en efectivo y máquina sin cambio|Presenta mensaje de cambio no disponible|Sin venta|
|El producto no llega a entregarse|Presenta mensaje de incidencia en la entrega|Sin venta|

En los casos sin venta el saldo no se modifica, y el Comprador puede volver a invocar comprar().

## Decisiones de modelado

1. La introducción de saldo no es un caso de uso. Introducir monedas es una acción repetida que solo incrementa el saldo, y la tarjeta únicamente autoriza un importe. Ninguna de las dos aporta por sí misma un resultado al Comprador, por lo que se representan como condición de entrada `[saldo disponible]`.
2. El caso de uso comienza con la selección realizada con saldo. Cuando se paga con tarjeta, la primera selección solo sirve para fijar el importe que se autoriza.
3. El origen del saldo determina la validación. Con efectivo, el precio no puede superar el saldo y la diferencia se devuelve como cambio. Con tarjeta, el precio debe coincidir con el saldo y no existe cambio.
4. Efectivo y tarjeta no se combinan. Las monedas introducidas durante una operación con tarjeta quedan retenidas y pasan a formar un saldo nuevo cuando esa operación termina.
5. Cada compra es una operación completa. El cambio se devuelve dentro de la propia compra y la máquina queda libre.
6. Un fallo finaliza el caso de uso. La especificación no contiene ciclos; el reintento se produce invocando de nuevo comprar() desde el contexto.
7. La especificación describe el comportamiento observable. No se incluyen detalles de implementación ni de hardware de la máquina.

## Supuestos pendientes de confirmar

- (*) Al cancelar una operación con tarjeta se anula el cobro y se devuelve el importe.
- (**) Tras una venta con tarjeta, las monedas retenidas pasan a ser el nuevo saldo.