## RETO 003
En este reto modelamos el comportamiento y los requisitos de una máquina expendedora situada en la **planta -2** de la universidad. Al tratarse de un entorno real con limitaciones técnicas —como una conexión Wi-Fi débil que puede fallar durante un cobro—, el objetivo no ha sido quedarnos solo en el camino principal, sino cubrir todo el ciclo de vida de dicha operación y sus posibles fallos.

Para estructurar el sistema, partimos del flujo central de **Comprar producto** y lo desglosamos en todas sus variantes y escenarios alternativos (Casos de Uso):
* **Gestión de pagos y alternativas:** Diferenciamos el pago en efectivo (controlando la disponibilidad de cambio o exigiendo importe exacto) del pago sin contacto con tarjeta, previendo caídas de red, rechazos bancarios o cancelaciones tanto manuales como por inactividad.
* **Control de fallos físicos:** Contemplamos excepciones críticas como productos agotados, monedas no válidas o atascos en el dispensador, asegurando que el sistema anule el cobro o devuelva el dinero y bloquee la ranura afectada.
* **Operación completa:** Además de la experiencia del cliente, integramos las tareas de explotación del operador (reposición, recarga de cambio y arqueo de caja) y las labores de diagnóstico del técnico de mantenimiento.

Todo este análisis se apoya en tres vistas complementarias: el **Diagrama de Contexto**, para delimitar la máquina frente a los actores y sistemas externos (pasarela bancaria, servidor central y temporizador); el **Diagrama de Casos de Uso**, donde organizamos las funcionalidades mediante relaciones de inclusión, extensión y generalización; y el **Diagrama de Actividades** junto con las **especificaciones detalladas**, que aterrizan el paso a paso y la gestión de cada excepción.
