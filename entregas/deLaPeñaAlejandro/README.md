# Reto 003 - Máquinas expendedoras

**Autor:** Alejandro de la Peña

Casos de uso para interactuar con las máquinas expendedoras de la Universidad Europea del Atlántico.

**Supuestos:** el pago es en efectivo. Cancelar la compra y recoger el producto y el cambio forman parte de `comprarProducto()`.

## Actores

|Actor|Descripción|
|-|-|
|Comprador|Persona que compra un producto en la máquina.|

## Casos de uso

|Caso de uso|Actor|Breve descripción|
|-|-|-|
|[comprarProducto()](img/reto003/estados/comprarProducto.svg)|Comprador|Elegir un producto, pagarlo y recogerlo con el cambio, o cancelar la compra.|

<div align=center>

|![](img/reto003/contexto/casosDeUso.svg)<hr>[Código fuente](plantUML/reto003/contexto/casosDeUso.puml)
|:-:

</div>

## Diagrama de contexto

<div align=center>

|![](img/reto003/contexto/contextoComprador.svg)<hr>[Código fuente](plantUML/reto003/contexto/contextoComprador.puml)
|:-:

</div>

## Detalle del caso de uso

### comprarProducto()

![](img/reto003/estados/comprarProducto.svg)

[Código fuente](plantUML/reto003/estados/comprarProducto.puml)
