# Entrega 003 - Máquina Expendedora de Uneatlantico

<div align=center>

|Actores y casos de uso|
|:-:|
|![](images/actores-casos-uso.svg)|
|<div align=right><sup><i>[Código fuente](modelosUML/actores-casos-uso.puml)</i></sup></div>|

|`comprarProducto()`|
|:-:|
|![](images/comprarProducto.svg)|
|<div align=right><sup><i>[Código fuente](modelosUML/especificacionComprarProducto.puml)</i></sup></div>|


Detallé el caso de uso `comprarProducto()` de forma que extraje toda la parte de introducir monedas o métodos de pago (ya que por lo conversado en clase llegué a la conclusión de que forman parte de algo externo como el contenedor de cambio de la máquina o el tarjetero) y dejé únicamente el proceso de validación del saldo en un bucle. Haciendo que, por ejemplo, para cualquier compra el detalle caiga en la rama de saldo insuficiente, pero igualmente me da la capacidad de introducir saldo y ejecutar la compra, y volver a seleccionar el producto. Siendo a mi criterio esta la forma más correcta de especificar el funcionamiento de las máquinas.


|`consultarPrecioDeProducto()`|
|:-:|
|![](images/consultarPrecioDeProducto.svg)|
|<div align=right><sup><i>[Código fuente](modelosUML/especificacionConsultarPrecioDeProducto.puml)</i></sup></div>|

Y añadí un caso de uso especifico para consultar el precio de cualquier producto en la máquina. Ya que estas máquinas tienen la capacidad de, utilizando el teclado numérico, consultar el precio de cualquiera de sus productos ingresando el código que sale visible en la máquina. Lo hice de tal forma que las únicas acciones que toma el actor `Comprador` es digitar en el teclado, y si es o no un código válido el sistema presentará el precio o me permitirá digitar otro número. Puede ser opcional, pero me pareció un buen añadido considerando lo comentado en clase.

</div>