# Máquina Expendedora — Especificación de Requisitos (RUP)

## Resumen de la tarea

Esta entrega recoge la especificación de la disciplina de **Requisitos (RUP)** para el sistema de una **Máquina Expendedora** que acepta exclusivamente **monedas** (sin billetes) y **métodos de pago electrónicos**. El trabajo cubre las tres actividades principales de requisitos sobre el dominio:

1. **Identificación de actores, casos de uso y contextos**: listado de los actores activos del sistema (`Comprador`, `Operador`, `Tecnico` y `PersonalNoAutenticado` para autenticación), sus 16 casos de uso (solo listados por actor, sin relaciones de inclusión ni extensión) y los diagramas de contexto que definen qué casos de uso son invocables en cada estado.
2. **Priorización de casos de uso**: ordenación multicriterio de los casos de uso en 4 iteraciones en función del riesgo técnico, la contribución arquitectónica, las dependencias y el valor de negocio.
3. **Detalle de casos de uso**: especificación completa mediante diagramas de estado PlantUML (vocabulario cerrado Actor/Sistema y semántica de colores verde/rojo/azul) de los **7 casos de uso del `Comprador`**: consulta de catálogo, selección de producto, pago con monedas, pago con método electrónico, dispensación, devolución de cambio y cancelación de compra.

## Documentación

1. [Actores y casos de uso](01-actores-casos-uso.md)
2. [Priorización de casos de uso](02-priorizacion.md)
3. [Detalle de casos de uso](03-detalle-casos-uso.md)

## Glosario del dominio

| Término | Definición |
| --- | --- |
| **Producto** | Artículo ofertado con código único, nombre, precio unitario y disponibilidad. |
| **Compartimento** | Ubicación física identificada por un código asignado a un producto con una capacidad máxima. |
| **Stock** | Cantidad de unidades disponibles de un producto en compartimentos habilitados. |
| **Saldo** | Importe en monedas acumulado por el `Comprador` durante una sesión de compra en curso. |
| **Cambio** | Importe excedente (`saldo - precio`) que se devuelve en monedas tras un pago con monedas superior al precio. |
| **Fondo de cambio** | Reserva de monedas destinada a cubrir la devolución de cambio. |
| **Método de pago electrónico** | Medio de pago sin monedas admitido por la máquina (tarjeta contactless/chip, móvil o dispositivo equivalente). |
| **Estado de servicio** | Situación operativa de la máquina: `EN_SERVICIO`, `MANTENIMIENTO` o `FUERA_DE_SERVICIO`. |
| **Incidencia** | Anomalía física u operativa registrada (fallo de entrega, atasco de monedas o fallo de devolución). |
