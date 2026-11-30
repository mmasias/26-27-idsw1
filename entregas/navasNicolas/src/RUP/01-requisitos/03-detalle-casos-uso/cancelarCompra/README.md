<div align=right>

<sub>[Al inicio](../../../../README.md) / [RUP](../../../README.md) / [Actores y casos de uso](../../01-actores-casos-uso/README.md) / [Priorización](../../02-priorizacion/README.md) / [**Detalle**](../README.md)</sub>

</div>

# Máquina Expendedora > cancelarCompra()

> |[🏠️](../../../../README.md)|[DdC](../../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/cancelarCompra/especificacion.svg)|
|-|
|<div align=right><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Comprador`|
|**Objetivo**|Anular la compra en curso antes de la entrega, liberar el producto y devolver el saldo en efectivo si existe|
|**Tipo**|Primario, esencial (`<<extend>>` de `realizarPago()`)|
|**Nivel**|Objetivo de usuario|

</div>

Usa transiciones en **azul (`#blue`)** siguiendo la convención semántica de `pyCelda` para cancelaciones explícitas del actor sin error del sistema; la rama **roja (`#red`)** queda reservada exclusivamente al fallo físico durante la devolución del efectivo.

- **Sin efectivo acumulado (`c1`)**: si el saldo es cero, se libera la reserva del producto y vuelve directamente a `REPOSO`.
- **Con efectivo acumulado (`c1` $\rightarrow$ `c2`)**: devuelve el 100 % del saldo acumulado antes de retornar a `REPOSO`; si falla la devolución física, registra una incidencia con el importe retenido y avisa al `Comprador`.
- **Requisitos no funcionales**: la cancelación y devolución del saldo deben completarse en menos de 3 segundos.

## Referencias

- [Diagrama de contexto de Comprador](../../01-actores-casos-uso/diagramaContextoComprador.puml) -- `COMPRA_PENDIENTE --> REPOSO : cancelarCompra()`
- [actoresCasosUsoComprador.puml](../../01-actores-casos-uso/actoresCasosUsoComprador.puml) -- `cancelarCompra ..> realizarPago : <<extend>>`
- [`seleccionarProducto()`](../seleccionarProducto/README.md) -- abre el estado `COMPRA_PENDIENTE` desde el cual es invocable
- [`pagarEnEfectivo()`](../pagarEnEfectivo/README.md) -- origen del saldo en efectivo que se devuelve al cancelar
