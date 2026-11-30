<div align=right>

<sub>[Al inicio](../../../README.md) / [RUP](../../README.md) / [Actores y casos de uso](../01-actores-casos-uso/README.md) / [Priorización](../02-priorizacion/README.md) / **Detalle**</sub>

</div>

# Detalle de casos de uso

Especificación detallada de los **7 casos de uso concretos del actor `Comprador`** catalogados en [`01-actores-casos-uso`](../01-actores-casos-uso/README.md), siguiendo el formato y las reglas de `pyCelda`.

<div align=center>

|Ejemplo: `seleccionarProducto()`|
|:-:|
|![](../../../images/RUP/01-requisitos/03-detalle-casos-uso/seleccionarProducto/especificacion.svg)|
|<sup><i>[Ficha completa](seleccionarProducto/README.md)</i></sup>|

</div>

## Estructura de cada caso de uso

Una carpeta por caso de uso (`consultarCatalogo/`, `seleccionarProducto/`, etc.), con dos ficheros:

- **`especificacion.puml`** -- el statechart PlantUML (`skinparam linetype polyline`), fuente de verdad del comportamiento.
- **`README.md`** -- ficha minimalista: cabecera de navegación, diagrama embebido, tabla de información del caso de uso (Actor, Objetivo, Tipo, Nivel), reglas clave y referencias al diagrama de contexto y catálogo.

## Reglas de `especificacion.puml`

- **Color semántico de la transición**:
  - **verde (`#green`)** -- camino de éxito.
  - **rojo (`#red`)** -- fallo de precondición, validación o entrega física.
  - **azul (`#blue`)** -- cancelación explícita del actor sin error del sistema.
- **Entrada y salida explícitas**: mismo nombre visible que en [`diagramaContextoComprador.puml`](../01-actores-casos-uso/diagramaContextoComprador.puml). Cada rama de fallo con destino distinto al de éxito tiene su transición reflejada en el diagrama de contexto.
- **Sub-estados de espera sin etiqueta visible** (`state " " as ...`) para los momentos en que el sistema ha presentado algo y espera al `Comprador`.
- **`<<choice>>`** para toda bifurcación de validación, cubriendo todas las posibilidades sin solapamientos.

### Vocabulario cerrado

Las notas de transición dentro del caso de uso emplean exclusivamente estos verbos de interacción:

|Actor|Sistema|
|-|-|
|`introduce`|`permite introducir`|
|`solicita introducir`|`permite solicitar`|
|`solicita`|`presenta` / `muestra` / `visualiza`|
|`selecciona`|`presenta selección de`|

Se excluyen pensamientos del actor, detalles de diseño de interfaz y cómputo interno del software; las postcondiciones de dominio se expresan únicamente en las transiciones de salida del caso de uso.

## Casos de uso detallados (`Comprador`)

<div align=center>

|Caso de uso|Paquete|Transición en contexto|Ficha|
|-|-|-|:-:|
|`consultarCatalogo()`|`Catalogo`|`REPOSO --> REPOSO`|[📃](consultarCatalogo/README.md)|
|`seleccionarProducto()`|`Catalogo`|`REPOSO --> COMPRA_PENDIENTE` (fallo: `REPOSO`)|[📃](seleccionarProducto/README.md)|
|`pagarEnEfectivo()`|`Pago`|`COMPRA_PENDIENTE --> PAGO_COMPLETADO` (parcial/fallo: `COMPRA_PENDIENTE`)|[📃](pagarEnEfectivo/README.md)|
|`pagarConTarjeta()`|`Pago`|`COMPRA_PENDIENTE --> PAGO_COMPLETADO` (fallo: `COMPRA_PENDIENTE`)|[📃](pagarConTarjeta/README.md)|
|`dispensarProducto()`|`Entrega`|`PAGO_COMPLETADO --> REPOSO`|[📃](dispensarProducto/README.md)|
|`devolverCambio()`|`Entrega`|Extensión de `dispensarProducto()` (`PAGO_COMPLETADO --> REPOSO`)|[📃](devolverCambio/README.md)|
|`cancelarCompra()`|`Pago`|`COMPRA_PENDIENTE --> REPOSO`|[📃](cancelarCompra/README.md)|

</div>
