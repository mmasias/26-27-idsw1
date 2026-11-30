# Reto 003 - Expendedoras

## Identificación de actores

| Actor | Descripción |
|---|---|
| Comprador | Persona que utiliza la máquina expendedora para adquirir un producto. |
| Reponedor/Administrador | Persona encargada de reponer los productos y gestionar la máquina expendedora. |

## Identificación de casos de uso

Se identifica el siguiente caso de uso para el comprador:

| Caso de uso | Actor | Descripción |
|---|---|---|
| comprarProducto() | Comprador | Adquirir un producto mediante el pago en efectivo o con tarjeta. |

Consultar el precio, seleccionar el producto, realizar el pago
y recoger el producto forman parte del mismo caso de uso, ya
que todas estas acciones tienen como objetivo adquirir un producto.

No se detallan los casos de uso del Reponedor/Administrador
porque quedan fuera del alcance del reto.

![Casos de uso](valdesCarlos/docs/casosDeUso.svg)

## Diagrama de contexto

El comprador puede iniciar una compra cuando la máquina
se encuentra disponible. Una vez finalizada o cancelada,
la máquina vuelve a estar disponible.

![Diagrama de contexto](valdesCarlos/docs/diagramaContexto.svg)

## Detallado de casos de uso

### comprarProducto()

| | |
|---|---|
| Actor | Comprador |
| Objetivo | Adquirir un producto de la máquina expendedora. |
| Precondición | La máquina se encuentra disponible. |
| Postcondición de éxito | El producto ha sido dispensado y se ha cobrado su importe. |
| Postcondición de fallo | La compra no se ha completado y no se mantiene ningún cobro por el producto no dispensado. |

#### Flujo principal

1. El Sistema permite seleccionar un producto.
2. El Comprador selecciona un producto.
3. El Sistema presenta el precio del producto y permite realizar el pago.
4. El Comprador realiza el pago.
5. El Sistema valida el pago.
6. El Sistema dispensa el producto.
7. El Sistema devuelve el cambio, si corresponde.
8. El Comprador recoge el producto y el cambio, si corresponde.

#### Flujos alternativos

| Situación | Comportamiento del sistema |
|---|---|
| Código incorrecto | Informa de que el producto no existe y permite seleccionar otro. |
| Producto agotado | Informa de que el producto no está disponible y permite seleccionar otro. |
| Efectivo insuficiente | Presenta el saldo y permite introducir más dinero. |
| Efectivo no aceptado | Devuelve el efectivo no aceptado. |
| Efectivo superior al precio | Devuelve la diferencia una vez dispensado el producto. |
| Cambio insuficiente | Informa de que no dispone de cambio y permite cancelar la compra. |
| Tarjeta rechazada | Informa de que no se ha podido realizar el pago y permite intentarlo de nuevo. |
| Cancelación de la compra | Cancela la operación y devuelve el saldo introducido, si corresponde. |
| Error en la dispensación | Informa del error y gestiona la devolución del importe. |

#### Diagrama de estados

![Comprar producto](valdesCarlos/docs/comprarProducto.svg)