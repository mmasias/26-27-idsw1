# Máquina Expendedora

<div align=right>

<sub>[RUP](RUP/README.md) / [Actores y casos de uso](RUP/01-requisitos/01-actores-casos-uso/README.md) / [Priorización](RUP/01-requisitos/02-priorizacion/README.md) / [Detalle](RUP/01-requisitos/03-detalle-casos-uso/README.md)</sub>

</div>

Especificación de la disciplina de **Requisitos (RUP)** para una **Máquina Expendedora**, elaborada con la metodología de `idsw1` y el formato de documentación y diagramación de `pyCelda`: el `Comprador` consulta productos, selecciona, paga (en efectivo o con tarjeta), recoge producto/cambio o cancela la operación; el `Operador` gestiona reposición, catálogo y caja; y el `Tecnico` realiza mantenimiento y diagnóstico.

## Por dónde empezar

|Si quieres...|Empieza por|
|-|-|
|Ver la trazabilidad general y acceder a cada artefacto|[Página general de RUP](RUP/README.md)|
|Ver los actores activos, sus casos de uso y diagramas de contexto|[Actores y casos de uso](RUP/01-requisitos/01-actores-casos-uso/README.md)|
|Consultar la priorización por riesgo, arquitectura y valor|[Priorización de casos de uso](RUP/01-requisitos/02-priorizacion/README.md)|
|Revisar el detalle completo de los casos de uso del `Comprador`|[Detalle de casos de uso](RUP/01-requisitos/03-detalle-casos-uso/README.md)|

## Contexto del actor `Comprador`

<div align=center>

|![](images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)|
|-|
|<div align=right><sup><i>[Código fuente](RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.puml)</i></sup></div>|

</div>

## Cómo está pensado por dentro

- **[Actores y casos de uso](RUP/01-requisitos/01-actores-casos-uso/README.md)** -- los actores activos del sistema (`Comprador`, `Operador`, `Tecnico` y `PersonalNoAutenticado` para el inicio de sesión), sin actores pasivos externos, con su diagrama de casos de uso y diagrama de contexto por actor.
- **[Priorización](RUP/01-requisitos/02-priorizacion/README.md)** -- orden de iteración justificado por riesgo técnico, contribución arquitectónica, dependencias y valor de negocio.
- **[Detalle de casos de uso](RUP/01-requisitos/03-detalle-casos-uso/README.md)** -- los 7 casos de uso concretos del `Comprador`, uno por carpeta, cada uno con su statechart `especificacion.puml` (en vocabulario cerrado Actor/Sistema) y ficha `README.md`.

## Glosario del dominio

|Término|Definición|
|-|-|
|**Producto**|Artículo ofertado con código único, nombre, precio unitario y disponibilidad.|
|**Compartimento**|Ubicación física identificada por un código asignado a un producto con una capacidad máxima.|
|**Stock**|Cantidad de unidades disponibles de un producto en compartimentos habilitados.|
|**Saldo**|Importe en efectivo acumulado por el `Comprador` durante una sesión de compra en curso.|
|**Cambio**|Importe excedente (`saldo - precio`) que se devuelve tras un pago en efectivo superior al precio.|
|**Fondo de cambio**|Reserva de monedas/billetes destinada a cubrir la devolución de cambio.|
|**Estado de servicio**|Situación operativa de la máquina: `EN_SERVICIO`, `MANTENIMIENTO` o `FUERA_DE_SERVICIO`.|
|**Incidencia**|Anomalía física u operativa registrada (fallo de entrega, atasco de cambio o fallo de devolución).|
