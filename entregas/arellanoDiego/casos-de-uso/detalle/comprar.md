# Caso de Uso: `comprar`

* **Actor:** Comprador
* **Precondición:** La máquina se encuentra en estado `MAQUINA_OPERATIVA`.
* **Puntos de extensión:**
  * *Pago en curso:* `<<extend>>` `cancelarCompra()`
  * *Liquidación de importe:* `<<extend>>` `devolverDinero()`

## Diagrama de especificación

![Diagrama de estados comprar()](comprar.svg)

* [Ver código fuente PlantUML](comprar.puml)