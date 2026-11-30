# Diagramas UML (PlantUML)

[← Volver al índice principal](../README.md)

## 1. Diagrama de Contexto

```plantuml
@startuml
left to right direction
skinparam shadowing false
skinparam roundcorner 10
skinparam defaultFontName Arial

actor "Cliente" as Cliente
actor "Operador /\nReponedor" as Operador
actor "Técnico de\nmantenimiento" as Tecnico

rectangle "Máquina Expendedora\n(Sistema)" as Sistema #E8F1FD

rectangle "Sistema bancario\n(Pasarela de pago)" as Banco <<sistema externo>> #F5F5F5
rectangle "Sistema central\n(Backoffice)" as Central <<sistema externo>> #F5F5F5
rectangle "Temporizador" as Temp <<sistema interno>> #F5F5F5

Cliente --> Sistema : Selección, efectivo/tarjeta,\ncancelación, reporte de incidencia
Sistema --> Cliente : Catálogo, saldo, producto,\ncambio y avisos

Operador --> Sistema : Autenticación, reposición,\nrecarga de cambio y precios
Sistema --> Operador : Recaudación, arqueo,\nestado e inventario

Tecnico --> Sistema : Autenticación, pruebas,\nreparación y reactivación
Sistema --> Tecnico : Alertas y estado\nde componentes

Sistema --> Banco : Solicitud de autorización,\nconfirmación / anulación (Wi-Fi)
Banco --> Sistema : Autorización, rechazo\no fallo de conexión

Sistema --> Central : Alertas (stock, cambio, avería)\ny registro de ventas
Central ..> Sistema : Actualización de precios\ny catálogo (opcional)

Temp --> Sistema : Evento de inactividad\n(timeout 60 s)
@enduml
```

---

## 2. Diagrama de Casos de Uso

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam defaultFontName Arial
skinparam nodesep 18
skinparam ranksep 55

' Actores primarios (izquierda)
actor "Cliente" as Cliente
actor "Operador /\nReponedor" as Operador
actor "Técnico de\nmantenimiento" as Tecnico

rectangle "Máquina Expendedora" {

  package "Compra y venta" {
    usecase "Comprar producto" as Comprar
    usecase "Consultar catálogo" as ConsultarCat
    usecase "Seleccionar producto" as Seleccionar
    usecase "Pagar" as Pagar
    usecase "Pagar en efectivo" as PagarEfectivo
    usecase "Pagar con tarjeta" as PagarTarjeta
    usecase "Cancelar compra" as Cancelar
    usecase "Dispensar producto" as Dispensar
    usecase "Devolver cambio" as Cambio
    usecase "Reportar incidencia" as Incidencia
  }

  package "Explotación y mantenimiento" {
    usecase "Reponer productos" as Reponer
    usecase "Retirar recaudación" as Recaudacion
    usecase "Recargar cambio" as RecargarCambio
    usecase "Configurar catálogo\ny precios" as Configurar
    usecase "Consultar estado\ne inventario" as ConsultarEstado
    usecase "Realizar mantenimiento" as Mantenimiento
    usecase "Generar alertas" as Alertas
  }
}

' Actores secundarios (derecha)
actor "Sistema bancario" as Banco <<sistema externo>>
actor "Temporizador" as Temp <<sistema interno>>
actor "Sistema central" as Central <<sistema externo>>

' Asociaciones Cliente
Cliente -- Comprar
Cliente -- Reportar
Cliente -- Incidencia

' Asociaciones Operador y Técnico
Operador -- Reponer
Operador -- Recaudacion
Operador -- RecargarCambio
Operador -- Configurar
Operador -- ConsultarEstado

Tecnico -- Mantenimiento
Tecnico -- ConsultarEstado

' Asociaciones actores secundarios
PagarTarjeta -- Banco
Cancelar -- Temp
Alertas -- Central

' Relaciones include
Comprar ..> ConsultarCat : <<include>>
Comprar ..> Seleccionar : <<include>>
Comprar ..> Pagar : <<include>>
Comprar ..> Dispensar : <<include>>
Mantenimiento ..> ConsultarEstado : <<include>>

' Especialización de Pagar
PagarEfectivo --|> Pagar
PagarTarjeta --|> Pagar

' Relaciones extend
Cancelar ..> Pagar : <<extend>>
Cambio ..> Dispensar : <<extend>>
Cambio ..> Cancelar : <<extend>>
Alertas ..> Dispensar : <<extend>>
@enduml
```

---

## 3. Diagrama de Actividades (Comprar producto)

```plantuml
@startuml
skinparam shadowing false
skinparam defaultFontName Arial

start
:Mostrar catálogo con precios y disponibilidad;
:Cliente elige método de pago;
:Mostrar saldo en pantalla;

repeat
  :Cliente introduce código de producto;
  if (¿Hay stock disponible?) then (No)
    :Mostrar "Agotado";
  else (Sí)
  endif
repeat while (¿Producto válido?) is (No)
-> Sí;

:Mostrar precio y solicitar pago;

if (¿Método de pago?) then (Efectivo)
  if (¿Hay cambio suficiente?) then (No)
    :Avisar "Solo importe exacto";
  else (Sí)
  endif

  while (¿Saldo < Precio?) is (Sí)
    if (¿Cliente cancela o timeout 60s?) then (Sí)
      :Devolver saldo introducido;
      :Volver a reposo;
      stop
    else (No)
      :Cliente introduce moneda o billete;
      if (¿Moneda/billete válido?) then (No)
        :Devolver moneda/billete y avisar;
      else (Sí)
        :Sumar al saldo en pantalla;
      endif
    endif
  endwhile (No)

else (Tarjeta)
  repeat
    :Cliente acerca tarjeta al lector;
    :Comprobar conexión Wi-Fi y enviar importe;
    if (¿Hay conexión Wi-Fi?) then (No)
      :Avisar sin conexión;
      if (¿Continúa en efectivo?) then (Sí)
        :Cambiar a pago en efectivo;
        break
      else (Cancelar)
        :Volver a reposo;
        stop
      endif
    else (Sí)
      if (¿Banco autoriza pago?) then (No)
        :Avisar tarjeta rechazada;
        if (¿Reintentar?) then (No)
          :Volver a reposo;
          stop
        endif
      else (Sí)
        :Reserva autorizada;
        break
      endif
    endif
  repeat while (¿Pago listo?) is (No)
endif

:Activar mecanismo para dispensar producto;

if (¿Sensor detecta caída del producto?) then (No)
  :Anular reserva tarjeta / Devolver efectivo;
  :Bloquear canal y generar alerta al operador;
  stop
else (Sí)
  if (¿Pago fue con tarjeta?) then (Sí)
    :Confirmar cobro definitivo al banco;
  else (Efectivo)
    if (¿Saldo > Precio?) then (Sí)
      :Devolver cambio;
    endif
  endif
  :Cliente retira producto (y cambio);
  :Registrar venta y descontar stock;
  :Volver a reposo;
  stop
endif
@enduml
```
