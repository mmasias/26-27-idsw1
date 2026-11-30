# Actores y casos de uso

[⬅ Volver al inicio](../../../README.md)

## Actores

| Actor | Descripción |
|-|-|
| **Comprador** | Persona que interactúa con la máquina expendedora universitaria para seleccionar, pagar y recoger un producto. |

## Catálogo de casos de uso

| Caso de uso | Descripción | Detalle |
|-|-|-|
| `comprarProducto()` | Permite seleccionar un producto mediante su código, abonar el importe (efectivo o tarjeta) y recogerlo tras la confirmación del sensor de caída. | [Ver detalle](../03-detalle-casos-uso/README.md) |

## Diagrama de actores y casos de uso

<div align=center>

|![](../../../images/actoresCasosUsoComprador.svg)|
|-|
|<div align=right><sup>Código fuente: [actoresCasosUsoComprador.puml](actoresCasosUsoComprador.puml)</sup></div>|

</div>

## Decisiones de alcance

- **Sin consulta de precios como caso de uso:** Los precios están indicados físicamente en los estantes de la máquina expendedora universitaria, por lo que el comprador no interactúa con el sistema solo para consultarlos.
- **Cancelación integrada:** Cancelar una compra no es un objetivo de valor independiente para el actor, sino un flujo alternativo dentro de `comprarProducto()`.
