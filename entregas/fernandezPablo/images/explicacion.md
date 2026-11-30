# Máquina Expendedora — Modelado UML (`comprar()`)

Este proyecto contiene el modelado UML del comportamiento de una **máquina expendedora** durante el proceso de adquisición de un producto. El diagrama está desarrollado en **PlantUML** bajo un enfoque de diagrama de estados aplicado a la especificación detallada de casos de uso.

---

## 1. Alcance y Actor del Sistema

* **Sistema:** Una única máquina expendedora (`MAQUINA_DISPONIBLE`).
* **Actor único:** **Comprador** (persona que interactúa con la máquina para adquirir un producto).
* **Caso de uso modelado:** `comprar()`.

---

## 2. Reglas de Negocio del Sistema

El funcionamiento de la máquina expendedora se rige por las siguientes reglas:

### Operación Unitaria
* Cada transacción corresponde estrictamente a **una única compra exitosa**.
* Una vez dispensado el producto, el sistema devuelve automáticamente cualquier saldo sobrante (en caso de pago en efectivo), reinicia el saldo a `0` y regresa al estado disponible. No es posible encadenar una segunda compra con el cambio restante.

### Flujo de Pago en Monedas
1. **Acumulación de saldo:** El comprador introduce monedas y el sistema registra el saldo acumulado.
2. **Selección y validación:** El comprador selecciona el producto deseado. Si hay stock disponible y el saldo es mayor o igual al precio, el sistema dispensa el producto (cae).
3. **Devolución de cambio:** Si el saldo introducido supera el precio del producto y la máquina dispone de cambio, devuelve automáticamente la totalidad del importe sobrante en monedas.
4. **Manejo de errores:** Si el saldo es insuficiente o el producto está agotado, el sistema muestra un mensaje de error y conserva el saldo introducido para que el comprador pueda añadir más monedas, elegir otro producto o cancelar.
5. **Cancelación:** Antes de confirmar una compra válida, el comprador puede cancelar la operación en cualquier momento para recuperar íntegramente las monedas introducidas.

### Flujo de Pago con Tarjeta
1. **Preselección y cobro:** El comprador preselecciona un producto, el sistema muestra su precio y activa el lector de tarjeta.
2. **Registro de saldo exacto:** Si el pago es autorizado, el sistema registra como saldo el importe exacto del producto preseleccionado.
3. **Restricción de selección:** Una vez autorizado el pago, el sistema bloquea la elección de artículos permitiendo únicamente dispensar el **producto preseleccionado** o **cualquier otro producto del mismo valor** (siempre que tenga stock).
4. **Rechazo de productos de distinto precio:** Si el comprador intenta seleccionar un producto de diferente valor o sin stock, el sistema rechaza la selección y mantiene la espera hasta que elija uno válido.
5. **Dispensación sin cambio:** Al confirmar el producto permitido, la máquina lo dispensa sin entregar cambio en monedas y da por finalizada la operación unitaria.

---

## 3. Convenciones del Diagrama (`comprar.puml`)

El flujo interno del caso de uso `comprar()` utiliza transiciones diferenciadas por color para distinguir cada escenario:

| Color de transición | Significado |
| :--- | :--- |
| **Verde (`#green`)** | Flujo principal y caminos de éxito (inicio de compra, validaciones correctas, dispensación y retorno a estado disponible). |
| **Azul (`#blue`)** | Cancelación voluntaria por parte del comprador y devolución del importe sin alterar el inventario. |
| **Rojo (`#red`)** | Flujos de excepción, pago denegado, producto agotado, saldo insuficiente o selección de producto no permitido. |

---

## 4. Estructura del Repositorio

```text
├── comprar.puml    # Código fuente del diagrama de estados en PlantUML
└── README.md       # Documentación del caso de uso y reglas del sistema