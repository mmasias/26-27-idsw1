# Máquina Expendedora — Entrega 003

**Sistema de Máquina Expendedora** modela la interacción del comprador con una máquina expendedora universitaria: selección de producto mediante código numérico, elección de método de pago (efectivo o tarjeta con reconfirmación), validación de importe/fondos y verificación física de entrega mediante sensor de caída.

## Por dónde empezar

| Si quieres... | Empieza por |
|-|-|
| Ver qué actor interactúa con el sistema y qué acción invoca | [Actores y casos de uso](RUP/01-requisitos/01-actores-casos-uso/README.md) |
| Consultar el flujo completo, alternativas y excepciones de compra | [Detalle del caso de uso: `comprarProducto()`](RUP/01-requisitos/03-detalle-casos-uso/README.md) |
| Revisar el código fuente PlantUML de los diagramas | Carpeta [`RUP/01-requisitos/`](RUP/01-requisitos/) |

## Actores y casos de uso

El alcance de esta entrega se centra exclusivamente en el actor **Comprador** y su único objetivo de valor frente a la máquina expendedora: **comprar un producto**.

<div align=center>

|![](images/actoresCasosUsoComprador.svg)|
|-|
|<div align=right><sup>Código fuente: [actoresCasosUsoComprador.puml](RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoComprador.puml)</sup></div>|

</div>

- **[Actores y casos de uso](RUP/01-requisitos/01-actores-casos-uso/README.md)** — define al actor `Comprador` y el caso de uso `comprarProducto()`. Acciones como consultar precios (visibles físicamente en el estante) o cancelar una operación en curso no se modelan como casos de uso independientes, sino como parte del contexto físico o flujos alternativos.

## Detalle del caso de uso: `comprarProducto()`

El diagrama de estados detalla la conversación entre el **Comprador** (estados de espera) y el **Sistema** (nodos de decisión `<<choice>>`), cubriendo tanto el flujo principal en efectivo como las ramas de tarjeta, cancelación y fallos de hardware.

<div align=center>

|![](images/comprarProducto.svg)|
|-|
|<div align=right><sup>Código fuente: [comprarProducto.puml](RUP/01-requisitos/03-detalle-casos-uso/comprarProducto.puml)</sup></div>|

</div>

<div align=right><sub>LEYENDA: Verde = flujo principal / éxito · Rojo = error o excepción (sin cobro / reembolso) · Azul = cancelación o espera de saldo.</sub></div>

### Reglas clave modeladas

- **Pago en efectivo:** Valida la autenticidad de cada moneda/billete, acumula saldo hasta cubrir el precio y entrega vuelto si existe excedente.
- **Pago con tarjeta:** Obliga al comprador a **teclear nuevamente el código del producto** antes de acercar la tarjeta y verifica fondos suficientes.
- **Garantía de cobro por sensor de caída:** En ambos métodos de pago, el cobro definitivo y el descuento de stock solo se ejecutan cuando el producto atraviesa el sensor de caída; si se atasca, el dinero se devuelve íntegramente y el carril pasa a *Fuera de servicio*.
- **Cancelación:** Disponible en cualquier punto previo a la dispensación, devolviendo el efectivo acumulado si aplica.

---

<sub>Entrega 003 — Ingeniería del Software. Los diagramas han sido generados en PlantUML siguiendo la notación de estados compuestos y decisiones diferenciadas (actor vs. sistema).</sub>
