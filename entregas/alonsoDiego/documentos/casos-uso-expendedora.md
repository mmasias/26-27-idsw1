# Actores y Casos de Uso · Máquinas Expendedoras (Planta -2)

Documentación de requisitos correspondiente a la interacción del comprador con las máquinas expendedoras de la planta -2.

---

## 1. Actor identificado

| Actor | Descripción |
| :--- | :--- |
| **`Comprador`** | Persona externa que acude a la máquina expendedora para consultar precios, adquirir productos (abonando en efectivo o con tarjeta) o cancelar una operación en curso. |

*(Alcance: quedan fuera de este modelo las operaciones internas de reposición de mercancía, recaudación y mantenimiento técnico).*

---

## 2. Catálogo de Casos de Uso

Los casos de uso se modelan a nivel de negocio siguiendo la convención `verboEntidad()`, agrupando los distintos medios de pago y reacciones del sistema dentro del objetivo completo del actor:

| Caso de uso | Actor | Objetivo de negocio |
| :--- | :--- | :--- |
| `consultarPrecio()` | `Comprador` | Conocer el importe y la disponibilidad de un producto introduciendo su código sin comprometer la compra. |
| `comprarProducto()` | `Comprador` | Adquirir un producto disponible abonando su importe mediante tarjeta o efectivo y recibiendo el artículo (y el cambio si procede). |
| `cancelarCompra()` | `Comprador` | Interrumpir explícitamente una compra antes de completarse el cobro para recuperar el dinero introducido. |

<div align="center">

| Diagrama de Actores y Casos de Uso |
| :---: |
| ![Diagrama de actores y casos de uso](../imagenes/diagrama-actores-casos-uso.svg) |
| <sup><i>[Código fuente PlantUML](../modelosUML/actoresCasosUsoComprador.puml)</i></sup> |

</div>

---

## 3. Especificación detallada de los Casos de Uso

### 3.1. `consultarPrecio()`

- **Actor:** `Comprador`
- **Objetivo:** Consultar el precio y la disponibilidad de un artículo de la máquina.
- **Precondiciones:** La máquina expendedora está operativa y en estado de reposo (`MAQUINA_EN_REPOSO`).
- **Flujo principal:**
  1. El `Comprador` introduce el código numérico del artículo deseado.
  2. El `Sistema` presenta el nombre, el precio y la disponibilidad del producto, quedando habilitado para el cobro.
- **Flujos alternativos / Excepciones:**
  - **E1 — Código inexistente o producto agotado:** El `Sistema` presenta un aviso de código inválido o artículo agotado y regresa al estado inicial.
- **Postcondiciones:**
  - **Éxito:** El `Comprador` conoce el precio del artículo y la máquina pasa a `PRODUCTO_SELECCIONADO`.
  - **Fallo:** La máquina permanece en `MAQUINA_EN_REPOSO`.

---

### 3.2. `comprarProducto()`

- **Actor:** `Comprador`
- **Objetivo:** Adquirir un producto de la máquina abonando su importe mediante tarjeta o efectivo.
- **Precondiciones:** La máquina está operativa, dispone de stock del artículo y se encuentra en `PRODUCTO_SELECCIONADO`.
- **Flujo principal (Pago con tarjeta):**
  1. El `Comprador` selecciona el medio de pago con tarjeta e introduce o acerca su tarjeta/dispositivo *contactless* al lector.
  2. El `Sistema` solicita la autorización del cobro a la entidad bancaria.
  3. Una vez autorizado el importe exacto, el `Sistema` presenta la confirmación del cobro y dispensa el producto seleccionado.
- **Flujos alternativos:**
  - **A1 — Pago en efectivo y devolución de cambio:**
    1. En el paso 1, el `Comprador` introduce monedas o billetes en la máquina.
    2. El `Sistema` muestra el saldo acumulado tras cada inserción.
    3. Al alcanzarse o superarse el importe del artículo, el `Comprador` solicita finalizar la compra.
    4. El `Sistema` dispensa el producto y, si el importe introducido supera el precio, devuelve el cambio correspondiente por la ranura de devolución.
- **Flujos de excepción:**
  - **E1 — Transacción rechazada (tarjeta denegada):** En el paso 2 del flujo principal, si la entidad bancaria rechaza el cargo o falla la lectura, el `Sistema` presenta un mensaje de transacción rechazada, no dispensa el producto y permite reintentar el pago (`PRODUCTO_SELECCIONADO`).
  - **E2 — Saldo insuficiente (efectivo):** En el flujo alternativo A1, si el efectivo introducido es inferior al precio del artículo, el `Sistema` presenta un aviso de saldo insuficiente y permite introducir más monedas/billetes o invocar `cancelarCompra()`.
- **Postcondiciones:**
  - **Éxito:** El `Comprador` obtiene el producto (y su cambio, si abonó en efectivo con importe superior), el stock del artículo disminuye en una unidad y la máquina regresa a `MAQUINA_EN_REPOSO`.
  - **Fallo:** No se entrega producto ni se retiene dinero del `Comprador` (`PRODUCTO_SELECCIONADO`).

---

### 3.3. `cancelarCompra()`

- **Actor:** `Comprador`
- **Objetivo:** Cancelar una operación de compra antes de que finalice el cobro y recuperar el importe introducido.
- **Precondiciones:** Existe una operación en curso (`PRODUCTO_SELECCIONADO`) antes de completarse la dispensación o el cargo bancario.
- **Flujo principal:**
  1. El `Comprador` solicita cancelar la operación pulsando el botón de devolución/cancelación.
  2. Si se había introducido dinero en efectivo, el `Sistema` presenta el importe íntegro devuelto.
  3. El `Sistema` anula la selección actual y restablece el visor.
- **Postcondiciones:**
  - **Éxito:** La selección queda anulada, el saldo introducido se devuelve íntegramente al `Comprador` y la máquina vuelve a `MAQUINA_EN_REPOSO`.

---

## 4. Diagrama de Contexto (`Comprador`)

Contextos de disponibilidad de los casos de uso según el estado de la operación:

- **`MAQUINA_EN_REPOSO` → `PRODUCTO_SELECCIONADO`**: mediante `consultarPrecio()` con un código válido (si falla, permanece en `MAQUINA_EN_REPOSO`).
- **`PRODUCTO_SELECCIONADO` → `MAQUINA_EN_REPOSO`**: al finalizar con éxito `comprarProducto()` o al ejecutar `cancelarCompra()`.
- **`PRODUCTO_SELECCIONADO` → `PRODUCTO_SELECCIONADO`**: si `comprarProducto()` falla por transacción rechazada o saldo insuficiente.

<div align="center">

| Diagrama de Contexto del Actor `Comprador` |
| :---: |
| ![Diagrama de contexto](../imagenes/diagrama-contexto.svg) |
| <sup><i>[Código fuente PlantUML](../modelosUML/diagramaContextoComprador.puml)</i></sup> |

</div>

---

## 5. Diagrama de Estados de la Máquina Expendedora

Comportamiento interno de la máquina frente a las entradas del comprador y validaciones (`<<choice>>`):

<div align="center">

| Diagrama de Estados |
| :---: |
| ![Diagrama de estados](../imagenes/diagrama-estados.svg) |
| <sup><i>[Código fuente PlantUML](../modelosUML/diagramaEstados.puml)</i></sup> |

</div>