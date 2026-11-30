# Especificación de Caso de Uso: Máquina Expendedora

## 1. Diagrama de Casos de Uso

```plantuml
@startuml casosDeUso

left to right direction

actor Comprador

usecase comprarProducto as "comprarProducto()"

Comprador -- comprarProducto

@enduml
```

## 2. Diagrama de Contexto del Estado

```plantuml
@startuml contextoComprador

left to right direction
skinparam linetype polyline

state EN_SERVICIO

[*] --> EN_SERVICIO

EN_SERVICIO --> EN_SERVICIO : comprarProducto()

@enduml
```

## 3. Ficha del Caso de Uso: `comprarProducto()`

* **Actor:** Comprador
* **Propósito:** Permitir al comprador seleccionar un producto disponible, abonar su importe y recibir el artículo junto con el cambio correspondiente.
* **Precondiciones:** La máquina se encuentra en estado `EN_SERVICIO`, cuenta con productos disponibles y dispone de cambio.
* **Postcondiciones:** Se ha entregado el producto, se ha reducido su stock en una unidad, se ha entregado el cambio exacto (si corresponde) y el sistema vuelve al estado `EN_SERVICIO`.

## 4. Flujo de Eventos

### Flujo Principal

1. El **comprador** solicita comprar producto.
2. El **comprador** introduce código de producto.
3. El **sistema** verifica disponibilidad, presenta precio y permite introducir dinero o cancelar.
4. El **comprador** introduce dinero.
5. El **sistema** verifica que el importe es suficiente y que dispone de cambio, entrega producto y cambio.
6. El caso de uso finaliza y el sistema retorna a `EN_SERVICIO`.

### Flujos Alternativos y Excepciones

* **FA-01 (Producto agotado - en paso 3):** El **sistema** presenta producto agotado y finaliza el caso de uso retornando a `EN_SERVICIO`.
* **FA-02 (Importe insuficiente - en paso 5):** El **sistema** presenta importe pendiente y vuelve al paso 4 para permitir seguir introduciendo dinero.
* **FA-03 (Sin cambio suficiente - en paso 5):** El **sistema** devuelve el dinero introducido, presenta introducir importe exacto y finaliza retornando a `EN_SERVICIO`.
* **FA-04 (Cancelación - en paso 4):** El **comprador** solicita cancelar; el **sistema** devuelve el dinero introducido y finaliza retornando a `EN_SERVICIO`.

## 5. Requisitos No Funcionales

* **Precisión:** Cálculo exacto (100%) del importe acumulado, importe pendiente y cambio a devolver.
* **Tiempo de respuesta:** Validación del código de producto y de cada importe introducido en menos de 0,5 segundos.

## 6. Diagrama de Estados Detallado (`comprarProducto()`)

```plantuml
@startuml comprarProducto

skinparam linetype polyline

EN_SERVICIO -[#green]-> comprarProducto
note on link
<b>Comprador</b> solicita comprar producto
end note

state comprarProducto as "comprarProducto()" {

    state " " as EsperandoPago
    state c1 <<choice>>
    state c2 <<choice>>

    [*] -[#green]-> c1
    note on link
    <b>Comprador</b> introduce código de producto
    end note

    c1 -[#red]-> [*]
    note on link
    producto agotado
    <b>Sistema</b> presenta producto agotado
    end note

    c1 -[#green]-> EsperandoPago
    note on link
    producto disponible
    <b>Sistema</b> presenta precio
    <b>Sistema</b> permite introducir dinero o cancelar
    end note

    EsperandoPago -[#green]-> c2
    note on link
    <b>Comprador</b> introduce dinero
    end note

    c2 -[#green]-> EsperandoPago
    note on link
    importe insuficiente
    <b>Sistema</b> presenta importe pendiente
    end note

    c2 -[#green]-> [*]
    note on link
    importe suficiente
    <b>Sistema</b> entrega producto y cambio
    end note

    c2 -[#red]-> [*]
    note on link
    sin cambio suficiente
    <b>Sistema</b> devuelve el dinero introducido
    <b>Sistema</b> presenta introducir importe exacto
    end note

    EsperandoPago -[#blue]-> [*]
    note on link
    <b>Comprador</b> solicita cancelar
    <b>Sistema</b> devuelve el dinero introducido
    end note
}

state EN_SERVICIO_2 as "EN_SERVICIO"

comprarProducto -[#green]-> EN_SERVICIO_2

@enduml
```