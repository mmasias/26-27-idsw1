# Descripción de Casos de Uso - Máquina Expendedora

* Aunque la recomendación inicial del profesor Manuelo Masías sugería centrarse únicamente en el caso de uso principal (`comprar()`), se decidió incorporar `seleccionarIdioma()` y `consultarInformacion()`. El motivo es que ambos representan interacciones reales y puntos de entrada directos mediante los cuales el actor (`Cliente`) puede operar y "atacar" al sistema específico desde su estado de reposo (`EXPENDEDORA_DISPONIBLE`).
* Todos los casos de uso parten del estado previo `EXPENDEDORA_DISPONIBLE` y retornan a un alias de salida (`EXPENDEDORA_DISPONIBLE_SALIDA`) para evitar retrocesos visuales en el diagrama.

---

## Descripción de los Casos de Uso

### 1. `comprar()`
* **Descripción:** Permite al cliente adquirir un producto de la máquina expendedora.
* **Decisiones relevantes:** Se modeló una bifurcación inicial para soportar las dos secuencias habituales de interacción: seleccionar primero el producto o elegir primero el método de pago. Asimismo, se contemplaron bucles en azul para pagos parciales acumulados, la validación de correspondencia entre saldo y producto, la devolución de cambio cuando procede y la cancelación manual o por inactividad de 30 segundos (con devolución del importe introducido).

### 2. `seleccionarIdioma()`
* **Descripción:** Permite al cliente cambiar el idioma de la interfaz del sistema eligiendo entre una lista de idiomas disponibles.
* **Decisiones relevantes:** El sistema presenta los idiomas disponibles y permite confirmar una selección (actualizando el idioma activo) o abortar la operación manteniendo el idioma previo.

### 3. `consultarInformacion()`
* **Descripción:** Permite al cliente consultar los datos identificativos de la máquina expendedora y la información de contacto para asistencia.
* **Decisiones relevantes:** Al iniciarse, el sistema expone la versión del software, el identificador de la expendedora, el teléfono de asistencia y el correo electrónico de soporte..