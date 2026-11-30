# 🥤 Especificación de Casos de Uso: Máquina Expendedora

> **Disciplina:** Ingeniería de Requisitos (RUP)  
> **Enfoque:** Modelado de comportamiento e interacción desde la perspectiva del actor **Comprador**.

---

## 1. Modelo de Casos de Uso

El **Diagrama de Casos de Uso** delimita la frontera funcional del sistema para el actor externo **Comprador**. Establece la única interacción de alto nivel disponible para este perfil de usuario: la adquisición de un artículo mediante el caso de uso `comprarProducto()`.

<div align="center">

| ![Diagrama de Casos de Uso](https://github.com/Sara-Moreno-Andrade/26-27-idsw1-Sara-Moreno/blob/entrega-003/entregas/morenoSara/images/diagramaCasosDeUso.svg?raw=true)<hr>[📄 Ver código fuente (`diagramaCasosDeUso.puml`)](https://github.com/Sara-Moreno-Andrade/26-27-idsw1-Sara-Moreno/blob/entrega-003/entregas/morenoSara/modelosUML/diagramaCasosDeUso.puml) |
| :-: |

</div>

---

## 2. Contexto del Estado del Sistema

El **Diagrama de Contexto** muestra el ciclo de vida general de la máquina expendedora desde el punto de vista operativo del comprador. El sistema parte y retorna siempre al estado estable **`EN_SERVICIO`**, utilizando la ejecución de `comprarProducto()` como la transición principal que habilita la interacción transaccional.

<div align="center">

| ![Diagrama de Contexto del Estado](https://github.com/Sara-Moreno-Andrade/26-27-idsw1-Sara-Moreno/blob/entrega-003/entregas/morenoSara/images/diagramaContexto.svg?raw=true)<hr>[📄 Ver código fuente (`diagramaContexto.puml`)](https://github.com/Sara-Moreno-Andrade/26-27-idsw1-Sara-Moreno/blob/entrega-003/entregas/morenoSara/modelosUML/diagramaContexto.puml) |
| :-: |

</div>

---

## 3. Especificación Detallada: `comprarProducto()`

A continuación se detalla el contrato funcional y las condiciones operativas necesarias para llevar a cabo una compra exitosa.

### 📋 Ficha Técnica

| Atributo | Descripción |
| :--- | :--- |
| **Identificador** | `CU-01` — `comprarProducto()` |
| **Actor Principal** | **Comprador** |
| **Propósito** | Permitir al comprador seleccionar un artículo disponible, abonar su importe de forma acumulativa y recibir tanto el producto como el cambio exacto correspondiente. |
| **Precondiciones** | • La máquina se encuentra operativa en estado `EN_SERVICIO`.<br>• Existen productos con stock disponible.<br>• El sistema cuenta con fondo suficiente para entregar cambio. |
| **Postcondiciones** | • El producto ha sido dispensado al comprador.<br>• El inventario del artículo seleccionado se ha decrementado en $1$ unidad.<br>• Se ha entregado el cambio exacto (cuando el importe abonado supera el precio).<br>• El sistema retorna al estado `EN_SERVICIO`. |

---

### 🔄 Flujo de Eventos

La interacción sigue estrictamente el vocabulario de requisitos (sin referencias a componentes de interfaz gráfica ni intenciones internas del actor).

#### ✅ Flujo Principal (*Happy Path*)

| Paso | Interacción Actor — Sistema |
| :---: | :--- |
| **1** | El **comprador** solicita iniciar la compra de un producto. |
| **2** | El **comprador** introduce el código identificador del producto deseado. |
| **3** | El **sistema** verifica la disponibilidad del artículo, presenta su precio y permite introducir dinero o cancelar la operación. |
| **4** | El **comprador** introduce el dinero correspondiente. |
| **5** | El **sistema** valida que el importe acumulado sea suficiente y que exista cambio disponible, tras lo cual entrega el producto y el cambio correspondiente. |
| **6** | El caso de uso finaliza y el **sistema** retorna al estado `EN_SERVICIO`. |

#### ⚠️ Flujos Alternativos y Excepciones

| Código | Punto de desviación | Descripción y resolución del sistema |
| :--- | :--- | :--- |
| **`FA-01`** | **Paso 3** *(Producto agotado)* | Si no quedan existencias del código introducido, el **sistema** presenta un aviso de producto agotado y finaliza el caso de uso retornando directamente a `EN_SERVICIO`. |
| **`FA-02`** | **Paso 5** *(Importe insuficiente)* | Si la cantidad introducida es menor al precio del producto, el **sistema** presenta el importe pendiente y regresa al **Paso 4** para permitir seguir introduciendo dinero. |
| **`FA-03`** | **Paso 5** *(Sin cambio suficiente)* | Si el importe supera el precio pero la máquina no puede devolver la diferencia exacta, el **sistema** devuelve el dinero introducido, presenta el aviso de introducir importe exacto y retorna a `EN_SERVICIO`. |
| **`FA-04`** | **Paso 4** *(Cancelación voluntaria)* | En cualquier momento previo a la entrega, el **comprador** solicita cancelar; el **sistema** devuelve la totalidad del dinero introducido y finaliza retornando a `EN_SERVICIO`. |

---

## 4. Requisitos No Funcionales

Para garantizar una experiencia de compra fiable y segura, el caso de uso `comprarProducto()` está sujeto a los siguientes criterios de calidad:

* **🎯 Precisión financiera ($100\%$):** El cálculo del saldo acumulado, el importe pendiente y la diferencia a devolver como cambio debe ser exacto, sin margen de error en el conteo.
* **⚡ Tiempo de respuesta ($< 0.5\text{ s}$):** La validación del código de producto y el reconocimiento de cada moneda o billete introducido debe realizarse en menos de medio segundo.
* **🛡️ Integridad transaccional:** Ante cualquier interrupción inesperada durante el proceso de pago, el sistema debe asegurar la devolución íntegra del importe acumulado antes de reiniciar su estado operativo.

---

## 5. Diagrama de Estados Detallado (`comprarProducto()`)

El siguiente diagrama modela la lógica interna completa del caso de uso. Utiliza nodos de decisión (`<<choice>>`) para representar las bifurcaciones de stock y validación de pago, diferenciando visualmente las rutas exitosas (**verde**), las cancelaciones del usuario (**azul**) y las excepciones del sistema (**rojo**).

<div align="center">

| ![Diagrama de Estados Detallado](https://github.com/Sara-Moreno-Andrade/26-27-idsw1-Sara-Moreno/blob/entrega-003/entregas/morenoSara/images/diagramaEstados.svg?raw=true)<hr>[📄 Ver código fuente (`diagramaEstados.puml`)](https://github.com/Sara-Moreno-Andrade/26-27-idsw1-Sara-Moreno/blob/entrega-003/entregas/morenoSara/modelosUML/diagramaEstados.puml) |
| :-: |

</div>