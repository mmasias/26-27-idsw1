<div align=right>

<sub>[Al inicio](../README.md) / [Actores y casos de uso](01-requisitos/01-actores-casos-uso/README.md) / [Priorización](01-requisitos/02-priorizacion/README.md) / [Detalle](01-requisitos/03-detalle-casos-uso/README.md)</sub>

</div>

# RUP

Página concentradora de los artefactos RUP de la **Máquina Expendedora**: desde aquí se llega a cada actividad de la disciplina de Requisitos y a la trazabilidad por caso de uso.

## Artefactos concentradores

<div align=center>

|Requisitos — Identificación|Requisitos — Priorización|Requisitos — Detalle|
|:-:|:-:|:-:|
|[Actores y casos de uso](01-requisitos/01-actores-casos-uso/README.md)|[Priorización](01-requisitos/02-priorizacion/README.md)|[Detalle de casos de uso](01-requisitos/03-detalle-casos-uso/README.md)|

</div>

## Actividades cubiertas

<div align=center>

|Actividad|Índice|Casos de uso con ficha|
|-|-|:-:|
|Encontrar actores y casos de uso|[Actores y casos de uso](01-requisitos/01-actores-casos-uso/README.md)|15 (3 actores activos)|
|Priorizar casos de uso|[Priorización](01-requisitos/02-priorizacion/README.md)|15|
|Detallar casos de uso|[Detalle de casos de uso](01-requisitos/03-detalle-casos-uso/README.md)|7 (actor `Comprador`)|

</div>

## Trazabilidad por caso de uso

`📃` enlaza la ficha de detalle del caso de uso; `—` indica que el caso de uso queda fuera del alcance de detalle solicitado (solo se detalla el actor `Comprador`).

<div align=center>

|Caso de uso|Actor|Requisito (Detalle)|Análisis|Diseño|
|-|-|:-:|:-:|:-:|
|consultarCatalogo()|`Comprador`|[📃](01-requisitos/03-detalle-casos-uso/consultarCatalogo/README.md)|—|—|
|seleccionarProducto()|`Comprador`|[📃](01-requisitos/03-detalle-casos-uso/seleccionarProducto/README.md)|—|—|
|pagarEnEfectivo()|`Comprador`|[📃](01-requisitos/03-detalle-casos-uso/pagarEnEfectivo/README.md)|—|—|
|pagarConTarjeta()|`Comprador`|[📃](01-requisitos/03-detalle-casos-uso/pagarConTarjeta/README.md)|—|—|
|dispensarProducto()|`Comprador`|[📃](01-requisitos/03-detalle-casos-uso/dispensarProducto/README.md)|—|—|
|devolverCambio()|`Comprador`|[📃](01-requisitos/03-detalle-casos-uso/devolverCambio/README.md)|—|—|
|cancelarCompra()|`Comprador`|[📃](01-requisitos/03-detalle-casos-uso/cancelarCompra/README.md)|—|—|
|iniciarSesion()|`PersonalNoAutenticado`|—|—|—|
|cerrarSesion()|`Operador`, `Tecnico`|—|—|—|
|reponerStock()|`Operador`|—|—|—|
|gestionarCatalogo()|`Operador`|—|—|—|
|gestionarEfectivo()|`Operador`|—|—|—|
|consultarRegistros()|`Operador`|—|—|—|
|cambiarModoServicio()|`Tecnico`|—|—|—|
|diagnosticarSistema()|`Tecnico`|—|—|—|
|resolverIncidencia()|`Tecnico`|—|—|—|

</div>
