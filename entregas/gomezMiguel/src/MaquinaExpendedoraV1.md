## Maquina expendedora 

1. **CU-01: Ver producto en vitrina** *(Acción física fuera del software)*.
2. **CU-02: Introducir código (PIN)** del producto deseado.
3. **CU-03: Verificar si el PIN existe** en el catálogo de la máquina.
4. **CU-04: Verificar stock** disponible del artículo.
5. **CU-05: Introducir dinero en efectivo** (monedas o billetes).
6. **CU-06: Pagar con tarjeta** / contactless.
7. **CU-07: Verificar saldo suficiente** (tanto de efectivo acumulado como de fondos en tarjeta).
8. **CU-08: Descontar dinero** del saldo disponible.
9. **CU-09: Tirar (dispensar) producto** hacia la bandeja de entrega.
10. **CU-10: Agarrar producto** *(Acción física fuera del software)*.
11. **CU-11: Devolver cambio** restante.
12. **CU-12: Reponer productos y sacar dinero** *(Corresponde al Reponedor)*.

## 4. Problemas Detectados en el Borrador
* Escuche al profeor que decia que los actores solo son lo que que atacan, por lo cua el software no puede ser actor, y el reponedor quedafuera de zona y Se modelaron acciones puramente humanas (`Ver vitrina`, `Agarrar producto`) en las que el software no interviene.


## 5. Código UML (PlantUML) - Versión Borrador

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Cliente" as C
actor "Reponedor" as R

rectangle "Máquina Expendedora (Borrador)" {
  usecase "Ver producto en vitrina" as UC1
  usecase "Introducir código (PIN)" as UC2
  usecase "Verificar si el PIN existe" as UC3
  usecase "Verificar stock" as UC4
  usecase "Introducir efectivo" as UC5
  usecase "Pagar con tarjeta" as UC6
  usecase "Verificar saldo suficiente" as UC7
  usecase "Descontar dinero" as UC8
  usecase "Tirar producto" as UC9
  usecase "Agarrar producto" as UC10
  usecase "Devolver cambio" as UC11
  usecase "Reponer y sacar dinero" as UC12
}

' El cliente aparece conectado a tareas internas de la máquina
C --> UC1
C --> UC2
C --> UC3
C --> UC4
C --> UC5
C --> UC6
C --> UC7
C --> UC8
C --> UC9
C --> UC10
C --> UC11

' Actor fuera de alcance
R --> UC12
@enduml