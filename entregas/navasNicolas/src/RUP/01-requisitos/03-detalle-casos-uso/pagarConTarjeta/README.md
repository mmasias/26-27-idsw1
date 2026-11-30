<div align=right>

<sub>[Al inicio](../../../../README.md) / [RUP](../../../README.md) / [Actores y casos de uso](../../01-actores-casos-uso/README.md) / [Priorización](../../02-priorizacion/README.md) / [**Detalle**](../README.md)</sub>

</div>

# Máquina Expendedora > pagarConTarjeta()

> |[🏠️](../../../../README.md)|[DdC](../../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/pagarConTarjeta/especificacion.svg)|
|-|
|<div align=right><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Comprador`|
|**Objetivo**|Cubrir el importe exacto del producto seleccionado mediante pago electrónico|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

Especialización de `realizarPago()`. No se modela ningún actor pasivo externo para el servicio de autorización financiera: su resultado (autorizado, rechazado o no disponible) se representa como condiciones de guarda en `c2`, siguiendo el mismo criterio de `pyCelda`.

- **Saldo previo en efectivo**: si el `Comprador` había introducido efectivo parcial antes de elegir pago electrónico, el saldo previo en efectivo se devuelve íntegramente para no mezclar medios de pago.
- **Sin cargo en error**: lectura fallida, rechazo o indisponibilidad temporal mantienen el estado en `COMPRA_PENDIENTE` sin aplicar cargo alguno (self-loop reflejado en el diagrama de contexto).
- **Requisitos no funcionales**: resolución o expiración de la autorización en un máximo de 15 segundos; los datos sensibles del medio de pago no se almacenan ni se presentan en claro.

## Referencias

- [Diagrama de contexto de Comprador](../../01-actores-casos-uso/diagramaContextoComprador.puml) -- `COMPRA_PENDIENTE --> PAGO_COMPLETADO : pagarConTarjeta()`, self-loop en fallo o rechazo
- [actoresCasosUsoComprador.puml](../../01-actores-casos-uso/actoresCasosUsoComprador.puml) -- paquete `Pago`, especializa `realizarPago()`, `<<include>>` de `dispensarProducto()`
- [`dispensarProducto()`](../dispensarProducto/README.md) -- caso de uso incluido al autorizarse el cargo
- [`cancelarCompra()`](../cancelarCompra/README.md) -- alternativa disponible desde `COMPRA_PENDIENTE`
