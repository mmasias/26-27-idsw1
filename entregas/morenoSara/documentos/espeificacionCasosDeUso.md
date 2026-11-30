Especificación de Caso de Uso: Máquina Expendedora

1. Ficha del Caso de Uso: comprar()

Actor: Comprador

Propósito: Permitir al comprador seleccionar un producto disponible, abonar su importe y recibir el artículo junto con el cambio correspondiente.

Precondiciones: La máquina está operativa, cuenta con productos disponibles y dispone de cambio.

Postcondiciones: Se ha entregado el producto, se ha reducido su stock en una unidad y se ha entregado el cambio exacto (si corresponde).

2. Flujo de Eventos

Flujo Principal

El sistema solicita introducir el identificador de un producto.

El comprador introduce el identificador del producto.

El sistema presenta el precio del producto y solicita introducir el importe.

El comprador introduce un importe igual o superior al precio.

El sistema muestra el importe acumulado y entrega el producto.

El sistema entrega el cambio correspondiente (si el importe es mayor al precio).

El caso de uso finaliza.

Flujos Alternativos y Excepciones

FA-01 (Producto no válido o agotado - en paso 2/3): El sistema muestra un aviso de producto no disponible y vuelve al paso 1.

FA-02 (Importe insuficiente - en paso 4): El sistema muestra el importe acumulado y solicita el resto hasta alcanzar el precio.

FA-03 (Sin cambio disponible - en paso 4): El sistema muestra un aviso de cambio no disponible, devuelve el importe introducido y vuelve al paso 1.

FA-04 (Cancelación - antes del paso 5): El comprador solicita cancelar; el sistema devuelve el importe introducido y finaliza.

FA-05 (Fallo en entrega - en paso 5): El sistema muestra un aviso de incidencia, devuelve el importe introducido y finaliza.

3. Requisitos No Funcionales

Precisión: Cálculo exacto (100%) del importe acumulado y del cambio a devolver.

Tiempo de respuesta: Validación de cada importe introducido en menos de 0,5 segundos.

4. Diagrama de Estados (comprar.uml)

@startuml
title Diagrama de Estados - Comprar producto

hide empty description

[*] --> EnEspera

state "Máquina en espera" as EnEspera
state "Producto seleccionado" as Seleccionado
state "Importe acumulado" as Acumulando
state "Producto entregado" as Entregado
state "Cambio entregado" as Cambio
state "Importe devuelto" as Devuelto

EnEspera --> Seleccionado : Comprador introduce producto válido

EnEspera --> EnEspera : Producto no válido o agotado

Seleccionado --> Acumulando : Comprador introduce importe

Seleccionado --> Devuelto : Comprador solicita cancelar

Acumulando --> Acumulando : Importe insuficiente

Acumulando --> Devuelto : Comprador solicita cancelar

Acumulando --> Devuelto : Cambio no disponible

Acumulando --> Entregado : Importe suficiente

Entregado --> Devuelto : Fallo en la entrega

Entregado --> Cambio : Importe mayor al precio

Entregado --> [*] : Importe exacto

Cambio --> [*] : Finaliza compra
Devuelto --> [*] : Operación cancelada o fallida

note right of Seleccionado
El sistema presenta el precio del producto y solicita el importe.
end note

@enduml

