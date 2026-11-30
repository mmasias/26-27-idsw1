# Máquina Expendedora

Especificación de la disciplina de **Requisitos (RUP)** para una **Máquina Expendedora** que opera exclusivamente con **monedas** (sin billetes) y **métodos de pago electrónicos**, sin autenticación ni inicio de sesión: el `Comprador` consulta el catálogo, selecciona un producto, paga y recoge su producto y cambio; y el `Tecnico` gestiona la reposición, el catálogo, las monedas y el mantenimiento de la máquina.

## Por dónde empezar

| Si quieres... | Empieza por |
| --- | --- |
| Ver los dos actores activos, los 14 casos de uso listados y los diagramas de contexto | [Actores y casos de uso](01-actores-casos-uso.md) |
| Consultar el orden de iteraciones por riesgo, arquitectura, dependencias y valor | [Priorización de casos de uso](02-priorizacion.md) |
| Revisar la especificación paso a paso de los 7 casos de uso del `Comprador` | [Detalle de casos de uso](03-detalle-casos-uso.md) |
| Consultar los conceptos y términos cerrados del dominio | [Glosario del dominio](#glosario-del-dominio) |

## Roles del sistema

| Comprador | Técnico |
| --- | --- |
| Consulta el catálogo o introduce el código de un producto para ver su precio | Cambia el modo de servicio entre `EN_SERVICIO` y `EN_MANTENIMIENTO` |
| Carga saldo con monedas o habilita un método de pago electrónico (o cancela) | Repone stock, gestiona el catálogo, administra monedas y consulta registros |
| Vuelve a introducir el código ya con saldo cargado y retira producto y cambio | Diagnostica el sistema y resuelve incidencias físicas u operativas |

## Ciclo de compra (`Comprador`)

![Diagrama de contexto del Comprador](src/images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)

## Cómo está pensado por dentro

Tres piezas en orden descendente, de la más conceptual a la más concreta:

- **[Actores y casos de uso](01-actores-casos-uso.md)** — los dos actores activos del sistema (`Comprador` y `Tecnico`, sin usuario no autenticado ni inicio de sesión), sus 14 casos de uso únicamente listados por actor (sin relaciones de inclusión ni extensión) y el diagrama de contexto de cada rol fijando cuándo es invocable cada caso de uso.
- **[Priorización de casos de uso](02-priorizacion.md)** — planificación en 4 iteraciones priorizando en primer lugar los casos de uso de mayor riesgo transaccional y peso arquitectónico.
- **[Detalle de casos de uso](03-detalle-casos-uso.md)** — los 7 casos de uso del `Comprador`, uno debajo de otro en orden descendente, cada uno con su diagrama de estados PlantUML en vocabulario cerrado Actor/Sistema y su ficha resumida.

Las tres piezas son coherentes entre sí: el catálogo lista qué puede hacer cada actor, el diagrama de contexto fija desde qué estado se invoca cada caso de uso, la priorización ordena su construcción y el detalle especifica el comportamiento exacto de cada interacción.

## Glosario del dominio

| Término | Definición |
| --- | --- |
| **Producto** | Artículo ofertado con código único, nombre, precio unitario y disponibilidad. |
| **Compartimento** | Ubicación física identificada por un código asignado a un producto con una capacidad máxima. |
| **Stock** | Cantidad de unidades disponibles de un producto en compartimentos habilitados. |
| **Saldo** | Importe en monedas acumulado por el `Comprador` durante una sesión de compra en curso. |
| **Cambio** | Importe excedente (`saldo - precio`) que se devuelve en monedas tras un pago con monedas superior al precio. |
| **Fondo de cambio** | Reserva de monedas destinada a cubrir la devolución de cambio. |
| **Método de pago electrónico** | Medio de pago sin monedas admitido por la máquina (tarjeta contactless/chip, pago móvil o dispositivo equivalente). |
| **Estado de servicio** | Situación operativa de la máquina: `EN_SERVICIO`, `EN_MANTENIMIENTO` o `FUERA_DE_SERVICIO`. |
| **Incidencia** | Anomalía física u operativa registrada (fallo de entrega, atasco de monedas o fallo de devolución). |

---

<sub>Alcance de esta entrega: disciplina de Requisitos (RUP) para la Máquina Expendedora. Actores: `Comprador` y `Tecnico` (sin inicio de sesión). Medios de pago admitidos: monedas (sin billetes) y métodos de pago electrónicos. Los diagramas fuente PlantUML (`.puml`) se encuentran en `src/RUP/` y sus renders (`.svg`) en `src/images/RUP/`.</sub>
