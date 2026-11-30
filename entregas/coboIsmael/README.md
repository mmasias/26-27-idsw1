# Máquinas expendedoras de la planta -2

## Actor

**Comprador:** persona que consulta o compra productos en la máquina expendedora.

## Casos de uso

| Caso de uso | Objetivo | Prioridad |
|---|---|---|
| `consultarProductos()` | Conocer productos, precios y disponibilidad. | Media |
| `comprarProducto()` | Adquirir un producto. | Alta |

## Detalle de casos de uso

### consultarProductos()

**Precondición:** sistema disponible.

| Comprador | Sistema |
|---|---|
| Solicita consultar productos. | Presenta productos, precios y disponibilidad. |
| Solicita finalizar la consulta. | Finaliza la consulta. |

**Alternativa:** si no hay productos, el sistema informa de ello.

**Postcondición:** consulta finalizada sin cobro.

### comprarProducto()

**Precondición:** sistema disponible.

| Comprador | Sistema |
|---|---|
| Solicita comprar un producto. | Presenta la oferta y permite seleccionar. |
| Introduce la selección. | Presenta el precio y permite introducir el pago. |
| Introduce el pago. | Entrega el producto y el cambio, si procede, e informa del resultado. |

**Alternativas y excepciones:**

- Producto agotado o selección inválida: informa y permite seleccionar otro.
- Pago insuficiente, rechazado o falta de cambio: informa y permite completar o reintentar el pago.
- Cancelación antes de la entrega o fallo de entrega: devuelve o revierte el importe aportado e informa del resultado.
- Fallo de devolución o cambio: informa del importe pendiente y de cómo reclamarlo; bloquea nuevas compras.

**Postcondición:** producto entregado y precio cobrado, o compra finalizada sin cobro definitivo por un producto no entregado. Si queda un importe pendiente, se informa al comprador y el sistema queda no disponible.

## Requisitos especiales

- Admite efectivo y pago electrónico; una compra corresponde a un producto.
- No realiza cobros duplicados ni cobra definitivamente productos no entregados.

## Diagramas

- [Contexto](diagramaContexto.puml)
- [Especificación](diagramaEspecificacion.puml)
- [Estados](diagramaEstados.puml)
