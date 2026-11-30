<div align=right>

<sub>[Al inicio](../../../../README.md) / [RUP](../../../README.md) / [Actores y casos de uso](../../01-actores-casos-uso/README.md) / [Priorización](../../02-priorizacion/README.md) / [**Detalle**](../README.md)</sub>

</div>

# Máquina Expendedora > devolverCambio()

> |[🏠️](../../../../README.md)|[DdC](../../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/devolverCambio/especificacion.svg)|
|-|
|<div align=right><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Comprador`|
|**Objetivo**|Entregar al comprador la diferencia entre el efectivo introducido y el precio del producto adquirido|
|**Tipo**|Primario, esencial (`<<extend>>` de `dispensarProducto()`)|
|**Nivel**|Subfunción|

</div>

Extiende a [`dispensarProducto()`](../dispensarProducto/README.md) en el punto de extensión *tras confirmar entrega* únicamente bajo la condición `pago en efectivo y saldo > precio`. No es invocable de forma aislada; `dispensarProducto()` es completo sin esta extensión cuando el pago es exacto o con tarjeta (`<<extend>>`, no `<<include>>`).

- **Fallo físico durante la entrega (rama roja)**: si ocurre un atasco o fallo al entregar las monedas/billetes, se registra una incidencia con el importe exacto no entregado y se presentan instrucciones de reclamación al `Comprador`.
- **Requisitos no funcionales**: la suma de denominaciones entregadas debe coincidir exactamente con `saldo - precio`.

## Referencias

- [Diagrama de contexto de Comprador](../../01-actores-casos-uso/diagramaContextoComprador.puml) -- extensión en `PAGO_COMPLETADO --> REPOSO : dispensarProducto()`
- [actoresCasosUsoComprador.puml](../../01-actores-casos-uso/actoresCasosUsoComprador.puml) -- `devolverCambio ..> dispensarProducto : <<extend>>`
- [`dispensarProducto()`](../dispensarProducto/README.md) -- caso de uso base extendido
- [`pagarEnEfectivo()`](../pagarEnEfectivo/README.md) -- verifica previamente la disponibilidad de fondo de cambio
