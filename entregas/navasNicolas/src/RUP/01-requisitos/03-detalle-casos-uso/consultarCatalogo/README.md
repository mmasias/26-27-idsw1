<div align=right>

<sub>[Al inicio](../../../../README.md) / [RUP](../../../README.md) / [Actores y casos de uso](../../01-actores-casos-uso/README.md) / [Priorización](../../02-priorizacion/README.md) / [**Detalle**](../README.md)</sub>

</div>

# Máquina Expendedora > consultarCatalogo()

> |[🏠️](../../../../README.md)|[DdC](../../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)|**Detalle**|Análisis|Diseño|Desarrollo|Pruebas|
> |-|-|-|-|-|-|-|

<div align=center>

|![](../../../../images/RUP/01-requisitos/03-detalle-casos-uso/consultarCatalogo/especificacion.svg)|
|-|
|<div align=right><sup>Código fuente: [especificacion.puml](especificacion.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Comprador`|
|**Objetivo**|Visualizar los productos ofertados con su código, nombre, precio y disponibilidad|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|

</div>

Operación de solo lectura desde `REPOSO` que no modifica el estado de la máquina ni inicia una sesión de compra.

- **Catálogo vacío (rama roja)**: si ningún producto se encuentra activo en la máquina, presenta aviso de catálogo sin productos disponibles y retorna a `REPOSO`.
- **Requisitos no funcionales**: respuesta en menos de 1 segundo y disponibilidad sincronizada con el stock real de los compartimentos habilitados.

## Referencias

- [Diagrama de contexto de Comprador](../../01-actores-casos-uso/diagramaContextoComprador.puml) -- `REPOSO --> REPOSO : consultarCatalogo()`
- [actoresCasosUsoComprador.puml](../../01-actores-casos-uso/actoresCasosUsoComprador.puml) -- paquete `Catalogo`
- [`seleccionarProducto()`](../seleccionarProducto/README.md) -- paso siguiente habitual tras consultar el catálogo
