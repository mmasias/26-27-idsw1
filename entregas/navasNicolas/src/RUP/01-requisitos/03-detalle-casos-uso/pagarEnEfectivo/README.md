<div align=right>

<sub>[Al inicio](../../../../README.md) / [RUP](../../../README.md) / [Actores y casos de uso](../../01-actores-casos-uso/README.md) / [Priorización](../../02-priorizacion/README.md) / [**Detalle**](../README.md)</sub>

</div>

# Máquina Expendedora > pagarEnEfectivo()

> |[🏠️](../../../../README.md)|[DdC](../../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/pagarEnEfectivo/especificacion.svg)|
|-|
|<div align=right><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Comprador`|
|**Objetivo**|Cubrir el importe del producto seleccionado introduciendo monedas o billetes válidos|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

Especialización de `realizarPago()`. En lugar de incluir bucles internos de reintento, cada introducción que deje el saldo por debajo del precio (o que sea rechazada) sale a `COMPRA_PENDIENTE`, desde donde el `Comprador` puede volver a invocar `pagarEnEfectivo()`, cambiar a `pagarConTarjeta()` o invocar `cancelarCompra()` -- mismo criterio de ausencia de ciclos internos de `idsw1` y `pyCelda`.

- **Validación en dos niveles (`c1`, `c2`)**: primero se valida la pieza introducida (`c1`); si es válida, se evalúa si el saldo acumulado alcanza el precio y si el fondo de cambio cubre la diferencia (`c2`).
- **Falta de cambio exacto**: si `saldo > precio` pero el fondo de cambio no puede cubrir la diferencia, se devuelve el último efectivo introducido y permanece en `COMPRA_PENDIENTE`.
- **Requisitos no funcionales**: precisión contable del 100 % y validación de cada pieza en menos de 2 segundos.

## Referencias

- [Diagrama de contexto de Comprador](../../01-actores-casos-uso/diagramaContextoComprador.puml) -- `COMPRA_PENDIENTE --> PAGO_COMPLETADO : pagarEnEfectivo()`, self-loop en saldo parcial o rechazo
- [actoresCasosUsoComprador.puml](../../01-actores-casos-uso/actoresCasosUsoComprador.puml) -- paquete `Pago`, especializa `realizarPago()`, `<<include>>` de `dispensarProducto()`
- [`dispensarProducto()`](../dispensarProducto/README.md) -- caso de uso incluido al cubrir el importe
- [`devolverCambio()`](../devolverCambio/README.md) -- extensión aplicable si `saldo > precio`
- [`cancelarCompra()`](../cancelarCompra/README.md) -- devuelve el saldo acumulado si el `Comprador` decide abortar
