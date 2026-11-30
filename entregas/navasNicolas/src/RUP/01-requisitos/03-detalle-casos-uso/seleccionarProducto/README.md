<div align=right>

<sub>[Al inicio](../../../../README.md) / [RUP](../../../README.md) / [Actores y casos de uso](../../01-actores-casos-uso/README.md) / [Priorización](../../02-priorizacion/README.md) / [**Detalle**](../README.md)</sub>

</div>

# Máquina Expendedora > seleccionarProducto()

> |[🏠️](../../../../README.md)|[DdC](../../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/seleccionarProducto/especificacion.svg)|
|-|
|<div align=right><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Comprador`|
|**Objetivo**|Seleccionar un producto disponible por su código e iniciar una compra en curso|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

Es la puerta de entrada desde `REPOSO` hacia `COMPRA_PENDIENTE`: reserva temporalmente una unidad del producto y habilita las opciones de pago (`pagarEnEfectivo()`, `pagarConTarjeta()`) o cancelación (`cancelarCompra()`).

- **Asimetría de salidas (reflejada en el diagrama de contexto)**: si el código no existe, el stock es cero o el compartimento está bloqueado, el caso de uso termina por rama roja y hace self-loop a `REPOSO` sin iniciar sesión de compra.
- **Requisitos no funcionales**: validación y presentación en menos de 1 segundo; la reserva temporal mantiene consistencia del stock mientras dure la sesión.

## Referencias

- [Diagrama de contexto de Comprador](../../01-actores-casos-uso/diagramaContextoComprador.puml) -- `REPOSO --> COMPRA_PENDIENTE : seleccionarProducto()`, self-loop `REPOSO --> REPOSO` en fallo
- [actoresCasosUsoComprador.puml](../../01-actores-casos-uso/actoresCasosUsoComprador.puml) -- paquete `Catalogo`
- [`consultarCatalogo()`](../consultarCatalogo/README.md) -- consulta previa de códigos y precios
- [`pagarEnEfectivo()`](../pagarEnEfectivo/README.md) / [`pagarConTarjeta()`](../pagarConTarjeta/README.md) / [`cancelarCompra()`](../cancelarCompra/README.md) -- casos de uso habilitados en `COMPRA_PENDIENTE`
