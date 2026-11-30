| Atributo | Valor |
| :--- | :--- |
| **Nombre** | `comprar()` |
| **Actor** | Usuario |
| **Objetivo** | Elegir un producto disponible, pagarlo en efectivo o con tarjeta y recogerlo. |
| **Precondición** | La máquina está en estado `MAQUINA_DISPONIBLE`. |
| **Postcondición exitosa** | Producto entregado, cambio devuelto si corresponde, stock actualizado y máquina en `MAQUINA_DISPONIBLE`. |
| **Postcondición de cancelación / fallo** | Sin entrega ni cambio de stock, dinero devuelto o pago con tarjeta anulado, y máquina en `MAQUINA_DISPONIBLE`. |