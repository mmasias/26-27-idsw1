# Sistema de Máquina Expendedora (Análisis de Casos de Uso)

En este documento se detallan los casos de uso necesarios para modelar el proceso completo de compra y operación en una máquina expendedora, estructurando tanto las acciones que el usuario dispara en la interfaz como las validaciones internas (`<<include>>`) y flujos alternativos o de excepción (`<<extend>>`) que el sistema ejecuta para garantizar una transacción segura.

---

## Actores

* **Comprador (Actor Principal):** Representa a la persona que interactúa con la máquina para consultar precios, introducir efectivo (o acercar una tarjeta), elegir el producto deseado y recuperar su cambio o cancelar la operación.
* **Entidad Bancaria / Pasarela (Sistema Externo):** Servicio financiero con el que la máquina se comunica de forma automática para autorizar cobros con tarjeta o anular cargos en caso de fallo mecánico.
* **Técnico / Repositor (Actor Secundario):** Personal autorizado encargado de reabastecer productos, recargar el cajón de cambio y restablecer el sistema tras un bloqueo técnico (`Fuera de servicio`).

---

## Casos de Uso

### 1. Acciones iniciadas por el Comprador (y Mantenimiento)
Son los puntos de entrada al sistema, es decir, lo que los actores ejecutan directamente sobre la interfaz física de la máquina:

* **CU-01: Ingresar efectivo**
  El comprador introduce monedas o billetes en la ranura para ir acumulando crédito antes o durante su compra. Al hacerlo, el sistema dispara internamente la validación del dinero ingresado.
* **CU-02: Comprar producto (Seleccionar código/PIN)**
  Es el proceso principal. El comprador digita en el teclado el código numérico (PIN) del artículo que desea llevarse. A partir de esta acción, la máquina ejecuta en cadena todas sus comprobaciones de disponibilidad, saldo, cambio y entrega.
* **CU-03: Consultar precio y saldo**
  Antes de decidirse o mientras compra, el comprador puede mirar en la pantalla cuánto crédito tiene acumulado o marcar el código de un producto (sin haber metido dinero aún) para consultar cuánto cuesta.
* **CU-04: Solicitar devolución de cambio / Cancelar**
  Si el comprador se arrepiente antes de confirmar o tras recibir su producto le queda saldo a favor (o si expira el tiempo de inactividad), puede pulsar el botón de devolución para que la máquina le regrese el dinero sobrante.
* **CU-05: Reponer stock y restablecer sistema**
  El técnico abre la máquina en modo mantenimiento para recargar inventario, llenar el cajón de monedas de cambio y reiniciar el estado operativo si ocurrió una avería crítica.

---

### 2. Reacciones y validaciones internas de la Máquina
Son sub-casos de uso que nacen de las acciones anteriores mediante relaciones de inclusión (`<<include>>`) y extensión (`<<extend>>`). El comprador no los invoca directamente, sino que el sistema los dispara como respuesta:

* **CU-01.1: Validar autenticidad y actualizar saldo** *(Incluido en Ingresar efectivo)*
  Cada vez que entra una moneda o billete, la máquina verifica que sea auténtico y de denominación válida; si es correcto, suma su valor al saldo visible en pantalla; si es falso, lo expulsa.
* **CU-02.1: Verificar existencia de PIN y stock** *(Incluido en Comprar producto)*
  Al recibir un código, la máquina comprueba que la casilla exista y que quede al menos una unidad disponible en ese compartimento antes de procesar cualquier cobro.
* **CU-02.2: Verificar saldo y cambio disponible** *(Incluido en Comprar producto)*
  Si el pago es en efectivo, la máquina compara el precio del producto contra el crédito acumulado y verifica que disponga de monedas suficientes en el cajón para devolver el cambio exacto si sobra dinero.
* **CU-02.3: Descontar importe y activar dispensador** *(Incluido en Comprar producto)*
  Si todas las validaciones anteriores pasan, la máquina resta el costo del producto al saldo y activa el motor correspondiente para empujar el artículo hacia la bandeja.
* **CU-02.4: Verificar caída con sensor óptico** *(Incluido en Comprar producto)*
  Mientras el motor gira, el sensor óptico de la bandeja comprueba que el producto realmente haya caído antes de descontar el stock y cerrar la venta.
* **CU-06: Pagar con tarjeta** *(Extiende a Comprar producto)*
  Es el camino alternativo cuando el comprador selecciona un producto sin haber introducido efectivo (`saldo == 0`). La máquina solicita acercar la tarjeta o móvil al lector NFC/Chip.
* **CU-06.1: Validar autorización bancaria** *(Incluido en Pagar con tarjeta)*
  La máquina se comunica con la Entidad Bancaria para verificar fondos y autorizar el cobro antes de activar el motor dispensador.
* **CU-07: Gestionar atasco y revertir cobro** *(Extiende a Comprar producto)*
  Si el sensor óptico no detecta la caída del producto tras agotar el tiempo de entrega, la máquina informa del error, reintegra el efectivo al saldo o solicita a la Entidad Bancaria la anulación automática del cargo con tarjeta.
* **CU-04.1: Dispensar cambio restante** *(Incluido en Solicitar devolución)*
  Cuando el cliente pide su cambio o finaliza una compra con saldo sobrante, la máquina calcula la diferencia, deja el contador en cero y expulsa las monedas correspondientes.

---

## Diagrama de Casos de Uso (PlantUML)

```plantuml
@startuml
title Diagrama de Casos de Uso - Máquina Expendedora
left to right direction
skinparam packageStyle rectangle

actor "Comprador" as Comprador
actor "Técnico / Repositor" as Tecnico
actor "Entidad Bancaria" as Banco <<Sistema Externo>>

rectangle "Sistema de Máquina Expendedora" {

  ' --- Acciones directas ---
  usecase "CU-01: Ingresar efectivo" as CU01
  usecase "CU-02: Comprar producto\n(Seleccionar PIN)" as CU02
  usecase "CU-03: Consultar precio\ny saldo" as CU03
  usecase "CU-04: Solicitar devolución\nde cambio / Cancelar" as CU04
  usecase "CU-05: Reponer stock y\nrestablecer sistema" as CU05

  ' --- Sub-casos incluidos ---
  usecase "CU-01.1: Validar dinero\ny actualizar saldo" as CU01_1
  usecase "CU-02.1: Verificar PIN\ny stock disponible" as CU02_1
  usecase "CU-02.2: Verificar saldo\ny cambio disponible" as CU02_2
  usecase "CU-02.3: Descontar importe\ny activar dispensador" as CU02_3
  usecase "CU-02.4: Verificar caída\n(Sensor óptico)" as CU02_4
  usecase "CU-04.1: Dispensar\ncambio restante" as CU04_1

  ' --- Extensiones (Pago tarjeta y fallos) ---
  usecase "CU-06: Pagar con tarjeta" as CU06
  usecase "CU-06.1: Validar autorización\nbancaria" as CU06_1
  usecase "CU-07: Gestionar atasco\ny revertir cobro" as CU07

  ' Relaciones de Actores
  Comprador --> CU01
  Comprador --> CU02
  Comprador --> CU03
  Comprador --> CU04
  Tecnico --> CU05

  ' Relaciones <<include>>
  CU01 .> CU01_1 : <<include>>
  CU02 .> CU02_1 : <<include>>
  CU02 .> CU02_2 : <<include>>
  CU02 .> CU02_3 : <<include>>
  CU02 .> CU02_4 : <<include>>
  CU04 .> CU04_1 : <<include>>
  CU06 .> CU06_1 : <<include>>

  ' Relaciones <<extend>>
  CU06 .> CU02 : <<extend>>\n[saldo == 0]
  CU07 .> CU02 : <<extend>>\n[fallo sensor caída]

  ' Conexión con Sistema Externo
  CU06_1 -- Banco
  CU07 -- Banco
}

@enduml
```