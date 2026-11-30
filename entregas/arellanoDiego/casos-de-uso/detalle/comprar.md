# Especificación de Casos de Uso — Máquina Expendedora

Documentación de la **Disciplina de Requisitos (RUP)** correspondiente a las actividades de *Encontrar Actores y Casos de Uso*, *Estructurar el Modelo de Casos de Uso* y *Detallar Casos de Uso*.

---

## 1. Actores y Modelo de Casos de Uso

### Actor identificado
* **Comprador:** Persona que interactúa con la máquina expendedora para adquirir un producto mediante el abono de su importe.

### Casos de uso y relaciones (`<<extend>>`)
* **`comprar()`** *(Caso de uso base)*: Permite al Comprador seleccionar método de pago, indicar el código del producto, abonar el importe, confirmar el código y retirar el producto.
  * **Punto de extensión `Validación de producto`:** se extiende a **`notificarNoDisponibilidad()`** si `[Producto sin existencias o código inválido]`.
  * **Punto de extensión `Compra en curso`:** se extiende a **`cancelarCompra()`** si `[El Comprador solicita cancelar compra]`.
  * **Punto de extensión `Liquidación de importe`:** se extiende a **`devolverDinero()`** si `[Importe acumulado > Precio (cambio) o compra cancelada/abortada con saldo > 0]`.

### Diagrama de Casos de Uso (Contexto)

![Diagrama de Contexto - Comprador](01-actores-casos-uso/diagrama-contexto.svg)

<details>
<summary>Ver código fuente PlantUML (diagrama-contexto.puml)</summary>

```plantuml
@startuml
left to right direction
actor Comprador

rectangle "Máquina Expendedora" {
  usecase comprar as "comprar()
  --
  extension points
    Validación de producto
    Compra en curso
    Liquidación de importe"

  usecase cancelar as "cancelarCompra()"
  usecase devolver as "devolverDinero()"
  usecase noDisponible as "notificarNoDisponibilidad()"

  Comprador --> comprar

  noDisponible .> comprar : <<extend>>\n[Producto sin existencias o código inválido]\n(Validación de producto)
  cancelar .> comprar : <<extend>>\n[Comprador solicita cancelar compra]\n(Compra en curso)
  devolver .> comprar : <<extend>>\n[Saldo sobrante o compra cancelada/abortada]\n(Liquidación de importe)
}
@enduml