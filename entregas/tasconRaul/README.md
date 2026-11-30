# Sistema de Máquina Expendedora — Especificación de Casos de Uso

## Tabla de Contenidos

1. [Actores del Sistema](#actores-del-sistema)
2. [Diagrama de Casos de Uso](#diagrama-de-casos-de-uso-uml-25)
3. [Resumen de Casos de Uso](#resumen-de-casos-de-uso)
4. [Especificación Detallada](#especificación-detallada)

---

## Actores del Sistema

| Actor | Tipo | Descripción |
| :--- | :--- | :--- |
| **Comprador** | Primario | Persona física que interactúa directamente con la interfaz de la máquina expendedora para consultar el catálogo, seleccionar artículos, realizar el pago y retirar el producto. |
| **Pasarela de pago** | Secundario | Sistema externo (entidad bancaria / TPV) encargado de autorizar pagos electrónicos con tarjeta o NFC y procesar anulaciones o reembolsos en caso de fallo. |

---

## Diagrama de Casos de Uso (UML 2.5)

![Diagrama de Casos de Uso — Máquina Expendedora](./Diagramas/diagrama_casos_de_uso.svg)

<details>
<summary>Ver código fuente en PlantUML (<code>Diagramas/diagrama_casos_de_uso.puml</code>)</summary>

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Comprador" as Comprador
actor "Pasarela de pago" as Pasarela

rectangle "Máquina Expendedora" {
  usecase "CU-01: Consultar catálogo\ny precios" as CU01
  usecase "CU-02: Comprar producto" as CU02
  usecase "<i>CU-03: Procesar pago</i>" as CU03
  usecase "CU-03a: Pagar en efectivo\n(monedas y billetes)" as CU03a
  usecase "CU-03b: Pagar con tarjeta" as CU03b
  usecase "CU-04: Cancelar compra" as CU04
  usecase "CU-05: Devolver cambio" as CU05
  usecase "CU-06: Reembolsar por fallo\nde dispensación" as CU06
}

' Asociaciones con actores
Comprador -- CU01
Comprador -- CU02
CU03b -- Pasarela
CU06 -- Pasarela

' Inclusión obligatoria
CU02 ..> CU03 : <<include>>

' Generalización (el triángulo hueco apunta al padre CU-03)
CU03 <|-- CU03a
CU03 <|-- CU03b

' Extensiones (la flecha apunta al caso base extendido)
CU02 <.. CU04 : <<extend>>
CU03a <.. CU05 : <<extend>>
CU02 <.. CU06 : <<extend>>
@enduml
```

</details>

---

## Resumen de Casos de Uso

| ID | Caso de Uso | Relación UML | Objetivo |
| :--- | :--- | :--- | :--- |
| **CU-01** | Consultar catálogo y precios | Primario (directo) | Consultar productos disponibles, códigos, precios y stock. |
| **CU-02** | Comprar producto | Primario (directo) | Seleccionar un producto, abonarlo y recibirlo en la bandeja. |
| **CU-03** | *Procesar pago* *(abstracto)* | `«include»` desde CU-02 | Definir el proceso obligatorio de cobro antes de dispensar. |
| **CU-03a** | Pagar en efectivo (monedas y billetes) | Especialización de CU-03 | Validar efectivo ingresado y acumular saldo hasta cubrir el importe. |
| **CU-03b** | Pagar con tarjeta | Especialización de CU-03 | Gestionar el cobro electrónico mediante la pasarela de pago. |
| **CU-04** | Cancelar compra | `«extend»` hacia CU-02 | Abortar una operación antes de la dispensación y devolver el dinero. |
| **CU-05** | Devolver cambio | `«extend»` hacia CU-03a | Entregar el excedente cuando el efectivo ingresado supera el precio. |
| **CU-06** | Reembolsar por fallo de dispensación | `«extend»` hacia CU-02 | Revertir el cobro si el sensor detecta que el producto no cayó. |

---

## Especificación Detallada

### CU-01: Consultar catálogo y precios
* **Actor principal:** Comprador.
* **Precondiciones:** La máquina se encuentra encendida y en estado *En espera*.
* **Flujo principal:**
  1. El comprador observa la vitrina o introduce un código de producto mediante el teclado numérico.
  2. El sistema valida el código y muestra en pantalla el precio y la disponibilidad actual del artículo.
* **Flujos alternativos:**
  * **Código inexistente:** El sistema muestra el mensaje `"Código inválido"` y vuelve al estado inicial.
  * **Sin stock:** Si la cantidad disponible es $0$, el sistema muestra `"Producto agotado"`.
* **Postcondiciones:** El comprador conoce el precio y estado del producto; el estado interno y el inventario no sufren cambios.

---

### CU-02: Comprar producto
* **Actor principal:** Comprador.
* **Actor secundario:** Pasarela de pago (indirectamente a través de CU-03b o CU-06).
* **Precondiciones:** La máquina está operativa y existe al menos una unidad disponible del producto seleccionado.
* **Flujo principal:**
  1. El comprador introduce el código del producto deseado.
  2. El sistema verifica el stock y muestra el importe total a pagar.
  3. Se ejecuta obligatoriamente **CU-03 (*Procesar pago*)** mediante una de sus especializaciones (**CU-03a** o **CU-03b**).
  4. Una vez confirmado el cobro, el sistema activa el motor o espiral correspondiente para dispensar el artículo.
  5. El sensor óptico de caída confirma la entrega del producto.
  6. El sistema descuenta $1$ unidad del inventario y el comprador retira el artículo de la bandeja.
* **Puntos de extensión y flujos alternativos:**
  * **Cancelación (pasos 1 a 3):** Antes de activarse el dispensador, el comprador puede iniciar **CU-04 (Cancelar compra)**.
  * **Atasco o fallo mecánico (paso 5):** Si el sensor no detecta la caída tras el tiempo límite configurado, se activa **CU-06 (Reembolsar por fallo de dispensación)**.
* **Postcondiciones:** El comprador recibe el producto, el pago queda registrado y el inventario se decrementa en $1$ unidad.

---

### CU-03: *Procesar pago* (Caso de uso abstracto)
* **Relación:** Incluido obligatoriamente (`«include»`) desde **CU-02**.
* **Descripción:** Representa el contrato abstracto de pago que debe completarse antes de liberar el producto. No se instancia directamente; siempre se concreta mediante **CU-03a** o **CU-03b**.
* **Precondiciones:** Existe un producto seleccionado con stock disponible y precio asignado.
* **Postcondiciones:** El importe del producto queda completamente cubierto o autorizado.

---

### CU-03a: Pagar en efectivo (monedas y billetes)
* **Relación:** Especialización (generalización) de **CU-03**.
* **Actor principal:** Comprador.
* **Precondiciones:** Existe un producto seleccionado y los validadores de monedas/billetes están operativos.
* **Flujo principal:**
  1. El comprador introduce monedas y/o billetes en las ranuras correspondientes.
  2. El hardware validador comprueba la autenticidad y denominación de cada pieza, acumulando el saldo en pantalla.
  3. El proceso continúa hasta que $\text{saldo ingresado} \ge \text{precio}$.
  4. Si $\text{saldo ingresado} > \text{precio}$, se activa **CU-05 (Devolver cambio)**.
* **Excepciones:**
  * **Efectivo no reconocido o dañado:** El validador rechaza la moneda o billete y lo devuelve inmediatamente sin sumarlo al saldo.
  * **Sin cambio disponible:** Si la máquina no dispone de monedas suficientes para garantizar el cambio, muestra el aviso `"Importe exacto"` antes de completar el cobro o permite cancelar recuperando el dinero ingresado.
* **Postcondiciones:** El efectivo queda almacenado en la caja de la máquina y el pago queda confirmado.

---

### CU-03b: Pagar con tarjeta
* **Relación:** Especialización (generalización) de **CU-03**.
* **Actores:** Comprador (primario), Pasarela de pago (secundario).
* **Precondiciones:** Existe un producto seleccionado y el lector TPV/NFC tiene conectividad activa.
* **Flujo principal:**
  1. El comprador acerca (NFC/contactless) o inserta su tarjeta bancaria en el lector.
  2. El sistema envía la solicitud de autorización por el importe exacto al actor secundario **Pasarela de pago**.
  3. La pasarela valida la operación y devuelve una respuesta de aprobación.
  4. El sistema muestra la confirmación en pantalla y da por completado el pago.
* **Excepciones:**
  * **Operación denegada o error de red:** La pasarela rechaza el cobro o vence el tiempo de espera; el sistema informa el error y permite reintentar otro medio de pago o cancelar la compra (**CU-04**).
* **Postcondiciones:** El cobro electrónico queda autorizado por el importe exacto del producto.

---

### CU-04: Cancelar compra
* **Relación:** Extiende (`«extend»`) a **CU-02**.
* **Actor principal:** Comprador.
* **Precondiciones:** Existe una transacción en curso y el mecanismo de dispensación todavía no se ha activado.
* **Flujo principal:**
  1. El comprador pulsa el botón físico de cancelación o expira el temporizador de inactividad del sistema.
  2. Si el comprador había ingresado efectivo, el sistema devuelve el importe íntegro acumulado por la bandeja de devolución.
  3. Si existía una preautorización electrónica pendiente, el sistema solicita su anulación a la **Pasarela de pago**.
  4. El sistema limpia la selección y retorna al estado *En espera*.
* **Postcondiciones:** La transacción queda anulada sin cargos al comprador ni modificaciones en el inventario.

---

### CU-05: Devolver cambio
* **Relación:** Extiende (`«extend»`) exclusivamente a **CU-03a**.
* **Actor principal:** Comprador.
* **Precondiciones:** El pago en efectivo ha sido completado y se cumple que $\text{saldo ingresado} > \text{precio}$.
* **Flujo principal:**
  1. El sistema calcula el monto a devolver:
     $$\text{cambio} = \text{saldo ingresado} - \text{precio}$$
  2. El algoritmo de dispensación selecciona la combinación óptima de monedas disponibles en los tubos de cambio.
  3. El dispensador libera las monedas hacia la bandeja de devolución y actualiza el conteo interno de caja.
* **Postcondiciones:** El comprador recibe el cambio exacto y el saldo interno de monedas queda actualizado.

---

### CU-06: Reembolsar por fallo de dispensación
* **Relación:** Extiende (`«extend»`) a **CU-02**.
* **Actores:** Comprador (primario), Pasarela de pago (secundario, solo para pagos con tarjeta).
* **Precondiciones:** El pago fue confirmado, el motor de dispensación se activó y el sensor óptico de caída no detectó el paso del producto.
* **Flujo principal:**
  1. El sistema realiza un intento adicional de giro de recuperación (opcional según el modelo de hardware).
  2. Si el sensor continúa sin detectar la caída, el sistema marca el carril o bandeja como *Fuera de servicio / Atascada*.
  3. El sistema ejecuta el reembolso según el método utilizado:
     * **Efectivo:** Devuelve el importe íntegro cobrado en monedas.
     * **Tarjeta:** Envía una solicitud de reversión del cargo a la **Pasarela de pago**.
  4. El sistema muestra un aviso en pantalla informando la incidencia y la devolución del dinero.
* **Postcondiciones:** El comprador recupera su dinero, el inventario no se descuenta de forma errónea y la ranura defectuosa queda bloqueada hasta recibir mantenimiento.

