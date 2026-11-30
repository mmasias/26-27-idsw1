# Sistema de Máquina Expendedora (Vista del Comprador)

En este documento se detallan los casos de uso necesarios para modelar el proceso completo de compra en una máquina expendedora, enfocándonos únicamente en la interacción entre el cliente y el sistema.

A diferencia de un primer acercamiento donde se suelen mezclar acciones físicas (como mirar la vitrina o recoger el producto con la mano) o roles administrativos (como el reponedor), aquí nos centramos exclusivamente en lo que el usuario dispara en la interfaz y en cómo la máquina responde internamente para validar y completar la compra.

---

## Actores

* **Comprador:** Es el único actor del sistema. Representa a la persona que interactúa con la máquina para consultar precios, introducir dinero (o usar tarjeta), elegir el producto que quiere y recuperar su cambio si le sobra saldo.

---

## Casos de Uso

### 1. Acciones iniciadas por el Comprador
Son los puntos de entrada al sistema, es decir, lo que el usuario hace directamente frente a la máquina:

* **CU-01: Ingresar efectivo**
  El comprador introduce monedas o billetes en la ranura para ir acumulando crédito antes o durante su compra. Al hacerlo, el sistema dispara internamente la validación del dinero ingresado.
* **CU-02: Comprar producto (Seleccionar código/PIN)**
  Es el proceso principal. El comprador digita en el teclado el código numérico (PIN) del artículo que desea llevarse. A partir de esta acción, la máquina ejecuta en cadena todas sus comprobaciones de seguridad, saldo y entrega. Si el cliente no usa efectivo, este caso puede extenderse hacia el pago con tarjeta.
* **CU-03: Consultar precio y saldo**
  Antes de decidirse o mientras compra, el comprador puede mirar en la pantalla cuánto crédito tiene acumulado o marcar el código de un producto (sin haber metido dinero aún) para ver cuánto cuesta.
* **CU-04: Solicitar devolución de cambio / Cancelar**
  Como el saldo queda disponible en la máquina después de comprar (o si el usuario se arrepiente antes de confirmar), el comprador puede pulsar el botón de devolución para que la máquina le regrese el dinero sobrante.

---

### 2. Reacciones y validaciones internas de la Máquina
Son sub-casos de uso que nacen de las acciones anteriores (`<<include>>` y `<<extend>>`). El comprador no los ejecuta directamente, sino que la máquina los dispara como respuesta:

* **CU-01.1: Validar dinero y actualizar saldo** *(Incluido en Ingresar efectivo)*
  Cada vez que entra una moneda o billete, la máquina verifica que sea auténtico y suma su valor al saldo visible en pantalla.
* **CU-02.1: Verificar existencia de PIN** *(Incluido en Comprar producto)*
  Lo primero que hace la máquina al recibir un código es comprobar que esa casilla realmente exista en su configuración. Si el usuario teclea un número inválido, el sistema avisa y detiene el proceso.
* **CU-02.2: Verificar stock disponible** *(Incluido en Comprar producto)*
  Una vez confirmado que el código existe, la máquina verifica que quede al menos una unidad disponible en ese compartimento antes de intentar cobrar.
* **CU-02.3: Verificar saldo suficiente** *(Incluido en Comprar producto)*
  La máquina compara el precio del producto contra el crédito acumulado por el cliente. Hasta que el saldo no sea igual o mayor al precio, el sistema no permite completar la compra.
* **CU-02.4: Descontar importe y dispensar producto** *(Incluido en Comprar producto)*
  Si todas las validaciones anteriores pasan, la máquina resta el costo del producto al saldo del cliente y activa el mecanismo motorizado para dispensar el artículo hacia la bandeja de entrega.
* **CU-05: Pagar con tarjeta** *(Extiende a Comprar producto)*
  Es el camino alternativo cuando el comprador prefiere pagar de forma electrónica en lugar de meter monedas. Al acercar la tarjeta o el móvil al lector, la máquina dispara la validación de fondos.
* **CU-05.1: Validar fondos de tarjeta** *(Incluido en Pagar con tarjeta)*
  La máquina comprueba si la tarjeta tiene saldo suficiente y autorización para cubrir el importe antes de dar la orden de dispensar el producto.
* **CU-04.1: Dispensar cambio restante** *(Incluido en Solicitar devolución)*
  Cuando el cliente pide su cambio, la máquina calcula el saldo sobrante, deja el contador en cero y expulsa las monedas correspondientes.

---

## Diagrama de Casos de Uso (PlantUML)

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Comprador" as C

rectangle "Sistema Máquina Expendedora" {
  ' --- Acciones del Comprador ---
  usecase "CU-01: Ingresar efectivo" as CU1
  usecase "CU-02: Comprar producto\n(Seleccionar PIN)" as CU2
  usecase "CU-03: Consultar precio\ny saldo" as CU3
  usecase "CU-04: Solicitar devolución\nde cambio / Cancelar" as CU4

  ' --- Reacciones y validaciones de la Máquina ---
  usecase "CU-01.1: Validar dinero\ny actualizar saldo" as CU1_1
  usecase "CU-02.1: Verificar existencia\nde PIN" as CU2_1
  usecase "CU-02.2: Verificar stock\ndisponible" as CU2_2
  usecase "CU-02.3: Verificar saldo\nsuficiente" as CU2_3
  usecase "CU-02.4: Descontar importe\ny dispensar producto" as CU2_4
  
  usecase "CU-05: Pagar con tarjeta" as CU5
  usecase "CU-05.1: Validar fondos\nde tarjeta" as CU5_1
  usecase "CU-04.1: Dispensar cambio\nrestante" as CU4_1
}

' Interacción directa del Comprador
C --> CU1
C --> CU2
C --> CU3
C --> CU4

' Reacciones obligatorias de la Máquina (<<include>>)
CU1 ..> CU1_1 : <<include>>

CU2 ..> CU2_1 : <<include>>
CU2 ..> CU2_2 : <<include>>
CU2 ..> CU2_3 : <<include>>
CU2 ..> CU2_4 : <<include>>

CU4 ..> CU4_1 : <<include>>
CU5 ..> CU5_1 : <<include>>

' Caminos alternativos (<<extend>>)
CU2 <.. CU5 : <<extend>>
@enduml