# Reto 003 - Máquina expendedora

**Autora:** Paula Oreja  
**Disciplina:** Requisitos  
**Versión:** 1.0  
**Fecha:** 30/11/2026

## Propósito

Representar el comportamiento de una máquina expendedora durante el proceso de compra mediante un diagrama de estados.

## Actores

| Actor | Descripción |
| :---: | --- |
| Comprador | Persona que interactúa con la máquina para adquirir un producto. |

## Caso de uso

| Atributo | Descripción |
| --- | --- |
| Nombre | comprarProducto() |
| Actor principal | Comprador |
| Objetivo | Adquirir un producto utilizando el saldo disponible. |
| Precondición | El sistema ha validado el saldo. |
| Postcondición exitosa | Producto entregado, saldo sobrante devuelto y vuelta al estado inicial. |
| Postcondición de cancelación | Saldo completo devuelto y vuelta al estado inicial. |

## Detalle del caso de uso

### comprarProducto()

![Diagrama de estados](./orejaPaula/DiagramaEstadosComprador.svg)

[Código fuente](./orejaPaula/diagramaEstadosComprador.puml)
## Flujo principal

| Comprador | Sistema |
| --- | --- |
| | Valida el saldo. |
| Selecciona un producto. | |
| Confirma la selección. | |
| | Comprueba que el saldo es suficiente. |
| | Dispensa el producto. |
| | Devuelve el saldo sobrante, si existe. |
| | Restablece el saldo a cero. |

## Flujos alternativos y excepciones

| Situación | Respuesta del sistema |
| --- | --- |
| Saldo inicial no válido | No comienza la compra. |
| Saldo insuficiente | Permite seleccionar otro producto. |
| Cancelación | Devuelve todo el saldo disponible. |
| Cambio de producto con tarjeta por otro del mismo precio | Permite modificar la selección. |
| Cambio de producto con tarjeta por otro de menor precio | Bloquea la máquina. |

## Reglas de negocio

- Introducir dinero queda fuera del caso de uso.
- La compra comienza con un saldo válido.
- Solo se permite adquirir un producto por operación.
- Se devuelve la totalidad del saldo sobrante.
- No se acumula saldo entre compras.
- Al completar o cancelar la compra, la máquina vuelve al estado inicial.

## Ejemplo

Si el comprador dispone de 5 € y adquiere un producto de 1,55 €, la máquina devuelve los 3,45 € restantes y vuelve al estado inicial con el saldo a cero.