<div align=right>

<sub>[Al inicio](../../../../README.md) / [RUP](../../../README.md) / [Actores y casos de uso](../../01-actores-casos-uso/README.md) / [Priorización](../../02-priorizacion/README.md) / [**Detalle**](../README.md)</sub>

</div>

# Máquina Expendedora > dispensarProducto()

> |[🏠️](../../../../README.md)|[DdC](../../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/dispensarProducto/especificacion.svg)|
|-|
|<div align=right><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Comprador`|
|**Objetivo**|Entregar físicamente el producto adquirido, consolidar la venta y cerrar la sesión de compra|
|**Tipo**|Primario, esencial (`<<include>>` de `pagarEnEfectivo()` y `pagarConTarjeta()`)|
|**Nivel**|Subfunción / cierre de transacción|

</div>

Caso de uso incluido automáticamente al entrar en `PAGO_COMPLETADO`. Garantiza la atomicidad entre entrega física, descuento de stock y consolidación del pago.

- **Punto de extensión (`tras confirmar entrega`)**: cuando la entrega física se confirma (`c1`), el pago fue en efectivo y `saldo > precio` (`c2`), se dispara la extensión [`devolverCambio()`](../devolverCambio/README.md).
- **Fallo de entrega (rama roja en `c1`)**: si la entrega física no se confirma, la venta no se consolida, no se descuenta stock, se registra una incidencia en el compartimento y se aplica reembolso automático (devolución de efectivo o anulación del cargo electrónico).
- **Requisitos no funcionales**: tiempo máximo de entrega de 10 segundos y atomicidad estricta entre confirmación física y cobro.

## Referencias

- [Diagrama de contexto de Comprador](../../01-actores-casos-uso/diagramaContextoComprador.puml) -- `PAGO_COMPLETADO --> REPOSO : dispensarProducto()`
- [actoresCasosUsoComprador.puml](../../01-actores-casos-uso/actoresCasosUsoComprador.puml) -- paquete `Entrega`, incluido por ambos medios de pago y extendido por `devolverCambio()`
- [`devolverCambio()`](../devolverCambio/README.md) -- extensión condicional cuando `saldo > precio`
- [`pagarEnEfectivo()`](../pagarEnEfectivo/README.md) / [`pagarConTarjeta()`](../pagarConTarjeta/README.md) -- casos de uso que incluyen a `dispensarProducto()`
