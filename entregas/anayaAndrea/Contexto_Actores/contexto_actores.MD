# Contexto y Actores

[← Volver al índice principal](../README.md)

## Descripción del sistema

La máquina expendedora está situada en la **planta -2** de la facultad, donde la conexión Wi-Fi puede ser débil o interrumpirse temporalmente.

* **Catálogo y pantalla:** Muestra los productos disponibles con su código, precio y stock, además de una mini pantalla que indica el saldo acumulado y los avisos al usuario.
* **Métodos de pago:** Acepta efectivo (monedas y billetes, devolviendo cambio si dispone de monedas suficientes) y pago sin contacto con tarjeta o móvil.
* **Operación y mantenimiento:** Permite tareas de reposición de productos, recarga de cambio, retirada de recaudación y resolución de incidencias.

---

## Actores

| Actor | Tipo | Responsabilidad |
| :--- | :--- | :--- |
| **Cliente** | Principal | Consulta el catálogo, selecciona un producto, realiza el pago (efectivo o tarjeta), recoge el producto/cambio y puede cancelar la compra o reportar incidencias. |
| **Operador / Reponedor** | Principal | Repone productos, recarga el depósito de cambio, retira la recaudación y configura precios o catálogo. |
| **Técnico de mantenimiento** | Principal | Diagnostica averías, realiza pruebas de componentes y repara fallos de hardware. |
| **Sistema bancario / Pasarela** | Secundario (externo) | Autoriza, confirma o rechaza los pagos realizados con tarjeta. |
| **Sistema central** | Secundario (opcional) | Recibe alertas de stock bajo, falta de cambio o averías, y sincroniza precios. |
| **Temporizador** | Secundario (interno) | Controla el tiempo de inactividad (60 s) para cancelar automáticamente compras pendientes. |
