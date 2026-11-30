# Propuesta de Casos de Uso: Actor `Comprador`

## 1. Enfoque de propuesta a nivel de abstracción

Para el actor **Comprador**, todas las interacciones con el sistema **Máquina Expendedora** se unifican bajo un único caso de uso principal: **`comprarProducto()`**.

Plantear acciones como *borrar selección*, *cancelar pedido* o *recibir devolución* como casos de uso independientes conectados directamente al actor resultaría redundante eimpreciso, por dos motivos:

1. **Dependencia del contexto de compra:** Ninguna de estas operaciones tiene sentido ni aporta valor por sí sola fuera de una transacción activa. Un comprador no acude a la máquina únicamente a borrar una selección o a cancelar un pedido; todas son abstracciones contenidas dentro del ciclo de vida de `comprarProducto()`.
2. **Selección numérica directa:** Al tratarse de una máquina expendedora donde la visualización física de los artículos ocurre fuera del sistema de software, el usuario introduce directamente el código numérico del producto. 


