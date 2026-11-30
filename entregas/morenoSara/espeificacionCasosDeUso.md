# Especificación de Casos de Uso: Máquina Expendedora

## 1. Actores y Casos de Uso Identificados

* **Actores del sistema:** Comprador, Reponedor.

* **Casos de uso del actor Comprador:**

  * `comprar()`

## 2. Detalle del Caso de Uso: `comprar()`

| Campo | Descripción | 
| ----- | ----- | 
| **Nombre** | Comprar | 
| **Actores** | Comprador | 
| **Propósito / Escenario** | Permite al comprador seleccionar un producto disponible, abonar su importe y recibir el producto junto con el cambio correspondiente si procede. | 
| **Precondiciones** | • La máquina se encuentra operativa.<br>• Existen productos con unidades disponibles.<br>• El sistema dispone de cambio suficiente (o indica importe exacto). | 
| **Postcondiciones** | • El producto ha sido entregado al comprador.<br>• Las existencias del producto se han reducido en una unidad.<br>• El importe abonado queda contabilizado en el sistema.<br>• Se ha entregado el cambio exacto al comprador (si corresponde). | 

### Flujo Principal (Happy Path)

1. El **sistema** solicita introducir el identificador de un producto y permite introducir importe.

2. El **comprador** introduce el identificador del producto deseado.

3. El **sistema** presenta el precio del producto y solicita introducir el importe correspondiente.

4. El **comprador** introduce el importe (igual o superior al precio del producto).

5. El **sistema** muestra el importe acumulado y entrega el producto.

6. El **sistema** entrega el cambio correspondiente (diferencia entre el importe introducido y el precio).

7. El caso de uso finaliza.

### Flujos Alternativos y Excepciones

* **En el paso 2 — Identificador no válido:**

  * 2a. El **comprador** introduce un identificador inexistente.

  * 2b. El **sistema** muestra un aviso de identificador no válido y vuelve al paso 1.

* **En el paso 3 — Producto sin existencias:**

  * 3a. El **sistema** detecta ausencia de unidades del producto seleccionado.

  * 3b. El **sistema** presenta un aviso de producto agotado y vuelve al paso 1.

* **En el paso 4 — Importe insuficiente:**

  * 4a. El **comprador** introduce una cantidad inferior al precio del producto.

  * 4b. El **sistema** muestra el importe acumulado y el importe restante requerido, retornando al paso 4 hasta alcanzar o superar el precio.

* **En cualquier paso previo al paso 5 — Cancelación por el comprador:**

  * \*a. El **comprador** solicita cancelar la operación.

  * \*b. El **sistema** devuelve la totalidad del importe introducido y finaliza el caso de uso.

* **En el paso 4 — Cambio insuficiente en el sistema:**

  * 4a. El **comprador** introduce un importe superior al precio, pero el **sistema** carece de cambio suficiente.

  * 4b. El **sistema** muestra un aviso de cambio no disponible, devuelve el importe introducido y vuelve al paso 1.

* **En el paso 5 — Incidencia en la entrega del producto:**

  * 5a. El **sistema** no logra dispensar el producto.

  * 5b. El **sistema** muestra un aviso de incidencia, devuelve el importe introducido y finaliza el caso de uso.

### Requisitos Especiales / No Funcionales

* **Precisión:** El cálculo del importe acumulado y del cambio debe tener una precisión del 100%, sin errores de redondeo.

* **Tiempo de respuesta:** La validación de cada fracción de importe introducida debe ejecutarse en un tiempo inferior a 0,5 segundos.

* **Recuperación ante fallos:** Ante una interrupción del suministro eléctrico durante la transacción, el sistema debe garantizar la devolución del importe introducido o completar la entrega tras el restablecimiento.

### Diagrama de Estados (`comprar.uml`)

```plantuml
@startuml
title Diagrama de Estados: comprar()

[*] --> EnEspera

EnEspera : entry / solicita introducir identificador y permite introducir importe
EnEspera --> ValidandoProducto : comprador introduce identificador
EnEspera --> AcumulandoImporte : comprador introduce importe

ValidandoProducto --> EnEspera : identificador inválido o producto agotado
ValidandoProducto --> EsperandoImporte : identificador válido y stock > 0

EsperandoImporte : entry / muestra precio y solicita introducir importe
EsperandoImporte --> AcumulandoImporte : comprador introduce importe
EsperandoImporte --> EnEspera : comprador solicita cancelar

AcumulandoImporte : do / muestra importe acumulado
AcumulandoImporte --> AcumulandoImporte : importe < precio [comprador introduce importe]
AcumulandoImporte --> DevolviendoImporte : comprador solicita cancelar
AcumulandoImporte --> DevolviendoImporte : importe > precio y cambio insuficiente
AcumulandoImporte --> EntregandoProducto : importe >= precio y cambio disponible

EntregandoProducto : do / entrega producto
EntregandoProducto --> DevolviendoImporte : incidencia en entrega
EntregandoProducto --> EntregandoCambio : entrega correcta y importe > precio
EntregandoProducto --> [*] : entrega correcta y importe == precio

EntregandoCambio : do / entrega cambio
EntregandoCambio --> [*]

DevolviendoImporte : do / devuelve importe introducido
DevolviendoImporte --> [*]
@enduml
```
