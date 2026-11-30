# Reto - Máquinas expendedoras

## Enunciado

Identificar y detallar los casos de uso necesarios para interactuar con las máquinas expendedoras de la -2

## 1. Identificación de actores y casos de uso

### Actor

| Actor | Descripción |
|---|---|
| Comprador | Usuario que interactúa con la máquina expendedora para adquirir productos de comida y bebida. |

### Casos de uso

| Caso de uso | Actor | Descripción |
|---|---|---|
| comprarProducto() | Comprador | Permite adquirir un producto de la máquina expendedora mediante el pago de su importe. |

### Diagrama de casos de uso

![Diagrama de casos de uso](images/casosDeUso.svg)

## 2. Detalle de los casos de uso

### comprarProducto()

El comprador solicita adquirir un producto. El sistema comprueba su disponibilidad, muestra su precio y permite realizar el pago o cancelar la compra.

El diagrama de especificación representa las posibles interacciones entre el comprador y el sistema.

- Verde: camino principal (Happy Path).
- Rojo: caminos de error.
- Azul: caminos alternativos.

![comprarProducto](images/comprarProducto.svg)