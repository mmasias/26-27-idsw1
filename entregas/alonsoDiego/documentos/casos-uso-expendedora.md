# Actores y Casos de Uso · Máquinas Expendedoras (Planta -2)


## 1. Actor identificado

| Actor | Descripción |
| :--- | :--- |
| **`Comprador`** | Persona externa que acude a la máquina expendedora para consultar precios, adquirir productos (abonando en efectivo o con tarjeta) o cancelar una operación en curso. |


---

## 2. Catálogo de Casos de Uso

Los casos de uso se modelan a nivel de negocio siguiendo la convención `verboEntidad()`, agrupando los distintos medios de pago y reacciones del sistema dentro del objetivo completo del actor:

| Caso de uso | Actor | Acción |
| :--- | :--- | :--- |
| `consultarPrecio()` | `Comprador` | Conocer el importe de un producto introduciendo su código sin comprometer la compra. |
| `comprarProducto()` | `Comprador` | Adquirir un producto disponible abonando su importe mediante tarjeta o efectivo y recibiendo el artículo (y el cambio si procede). |
| `cancelarCompra()` | `Comprador` | Interrumpir explícitamente una compra antes de completarse el cobro para recuperar el dinero introducido. |

<div align="center">

| Diagrama de Actores y Casos de Uso |
| :---: |
| ![Diagrama de actores y casos de uso](../imagenes/diagrama-actores-casos-uso.svg) |
| <sup><i>[Código fuente PlantUML](../modelosUML/actoresCasosUsoComprador.puml)</i></sup> |

</div>

---

## 3. Diagrama de Estados

<div align="center">

| Diagrama de Estados |
| :---: |
| ![Diagrama de estados](../imagenes/diagrama-estados.svg) |
| <sup><i>[Código fuente PlantUML](../modelosUML/diagramaEstados.puml)</i></sup> |

</div>