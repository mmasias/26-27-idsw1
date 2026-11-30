# 🥤 Modelado de una Máquina Expendedora

> **Contexto del sistema:**  
> Máquina expendedora situada en la **planta -2** de la universidad (donde la conexión Wi-Fi puede ser débil o caerse). Acepta **efectivo** (monedas y billetes) y **tarjeta/móvil** sin contacto. Dispone de un catálogo visible por ranuras numeradas (ej. `A1`, `B3`) y una mini pantalla que muestra el saldo disponible.

---

## 1. Actores

| Actor | Tipo | Descripción |
| :--- | :--- | :--- |
| **Cliente** | Principal | Compra productos y puede reportar incidencias. |
| **Operador / Reponedor** | Principal | Repone productos, recarga cambio, retira la recaudación y configura precios. |
| **Técnico de mantenimiento** | Principal | Diagnostica y repara averías de hardware. |
| **Pasarela de pago** | Secundario (externo) | Autoriza, confirma o anula los pagos con tarjeta/móvil. |
| **Sistema central (Backoffice)** | Secundario (externo) | Recibe alertas de stock/averías y registros de ventas. |
| **Temporizador** | Secundario (interno) | Dispara la cancelación automática por inactividad ($> 60\text{ s}$). |

---

## 2. Diagrama de contexto (PlantUML)

```plantuml
@startuml
left to right direction
skinparam shadowing false
skinparam roundcorner 10
skinparam defaultFontName Arial
skinparam nodesep 35
skinparam ranksep 60

actor "Cliente" as Cliente
actor "Operador /\nReponedor" as Operador
actor "Técnico de\nmantenimiento" as Tecnico

rectangle "Máquina Expendedora\n(Planta -2)" as Sistema #E8F1FD

rectangle "Pasarela de pago" as Pasarela <<sistema externo>> #F5F5F5
rectangle "Temporizador" as Temp <<sistema interno>> #F5F5F5
rectangle "Sistema central\n(Backoffice)" as Central <<sistema externo>> #F5F5F5

Cliente -[hidden]down- Operador
Operador -[hidden]down- Tecnico
Pasarela -[hidden]down- Temp
Temp -[hidden]down- Central

Cliente --> Sistema : Selección, efectivo/tarjeta,\ncancelación, reporte de incidencia
Sistema --> Cliente : Catálogo, saldo, producto,\ncambio, avisos y ref. incidencia

Operador --> Sistema : Autenticación, reposición,\nrecarga de cambio, precios y catálogo
Sistema --> Operador : Recaudación, arqueo,\nestado e inventario

Tecnico --> Sistema : Autenticación, pruebas,\nreparación y reactivación
Sistema --> Tecnico : Errores activos, alertas\ny estado de componentes

Sistema --> Pasarela : Solicitud de autorización,\nconfirmación / anulación (Wi-Fi)
Pasarela --> Sistema : Autorización, rechazo\no error de conexión

Temp --> Sistema : Evento de inactividad\n(timeout 60 s)

Sistema --> Central : Alertas (stock, cambio, avería)\ny registro de ventas
Central ..> Sistema : Actualización de precios\ny catálogo (opcional)
@enduml
```

---

## 3. Diagrama de casos de uso (PlantUML)

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false
skinparam defaultFontName Arial
skinparam nodesep 20
skinparam ranksep 45

' Actores primarios (izquierda)
actor "Cliente" as Cliente
actor "Operador /\nReponedor" as Operador
actor "Técnico de\nmantenimiento" as Tecnico

' Actores secundarios (derecha)
actor "Pasarela de pago" as Pasarela <<sistema externo>>
actor "Temporizador" as Temp <<sistema interno>>
actor "Sistema central\n(Backoffice)" as Central <<sistema externo>>

Cliente -[hidden]down- Operador
Operador -[hidden]down- Tecnico

Pasarela -[hidden]down- Temp
Temp -[hidden]down- Central

rectangle "Máquina Expendedora" {

  package "Compra y venta" {
    usecase "Consultar catálogo" as ConsultarCat
    usecase "Comprar producto" as Comprar
    usecase "Reportar incidencia" as Incidencia

    usecase "Seleccionar producto" as Seleccionar
    usecase "Pagar" as Pagar
    usecase "Vender producto" as Vender

    usecase "Pagar en efectivo" as PagarEfectivo
    usecase "Pagar con tarjeta" as PagarTarjeta
    usecase "Cancelar compra" as Cancelar
    usecase "Dispensar producto" as Dispensar
    usecase "Devolver cambio" as Cambio
  }

  package "Explotación y mantenimiento" {
    usecase "Reponer productos" as Reponer
    usecase "Retirar recaudación" as Recaudacion
    usecase "Recargar cambio" as RecargarCambio
    usecase "Configurar precios\ny catálogo" as Configurar
    usecase "Consultar estado\ne inventario" as ConsultarEstado
    usecase "Realizar mantenimiento" as Mantenimiento
    usecase "Generar alertas" as Alertas
  }
}

' Puntos de entrada del Cliente
Cliente -- ConsultarCat
Cliente -- Comprar
Cliente -- Incidencia

' Relaciones internas de Compra y venta
Comprar ..> Seleccionar : <<include>>
Comprar ..> Pagar : <<include>>
Comprar ..> Vender : <<include>>
Seleccionar ..> ConsultarCat : <<include>>

Pagar <|-- PagarEfectivo
Pagar <|-- PagarTarjeta

Cancelar .up.> Pagar : <<extend>>
Vender ..> Dispensar : <<include>>
Cambio .up.> Dispensar : <<extend>>
Cambio .up.> Cancelar : <<extend>>

' Asociaciones Operador y Técnico
Operador -- Reponer
Operador -- Recaudacion
Operador -- RecargarCambio
Operador -- Configurar
Operador -- ConsultarEstado

Tecnico -- ConsultarEstado
Tecnico -- Mantenimiento

Mantenimiento ..> ConsultarEstado : <<include>>
Alertas ..> Dispensar : <<extend>>

' Actores secundarios (borde derecho)
PagarTarjeta -- Pasarela
Cancelar -- Temp
Alertas -- Central
@enduml
```

---

## 4. Diagrama de actividades — Comprar producto (PlantUML)

```plantuml
@startuml
title Flujo de actividades: Comprar producto
skinparam shadowing false
skinparam defaultFontName Arial

start
:Mostrar catálogo con productos,\nprecios y disponibilidad;

repeat
  :Cliente selecciona producto\n(introduce código de ranura);
  if (¿Código válido y hay stock?) then (No)
    :Mostrar aviso «Agotado / Código inválido»;
  endif
repeat while (¿Código válido y hay stock?) is (No)
->Sí;

:Mostrar precio y medios de pago;

if (¿Medio de pago elegido?) then (Efectivo)
  if (¿Hay cambio suficiente?) then (No)
    :Mostrar aviso «Solo importe exacto»;
  else (Sí)
  endif

  repeat
    :Esperar moneda/billete;
    if (¿Cancela o inactividad > 60 s?) then (Sí)
      :Devolver saldo introducido;
      stop
    endif
    if (¿Moneda o billete válido?) then (No)
      :Rechazar y devolver moneda/billete;
    else (Sí)
      :Sumar importe al saldo;
    endif
  repeat while (¿Saldo >= Precio?) is (No)
  ->Sí;

else (Tarjeta / Móvil)
  repeat
    :Cliente acerca tarjeta/móvil;
    :Comprobar conexión Wi-Fi;
    if (¿Conexión con pasarela OK?) then (No / Timeout)
      :Avisar sin conexión;
      if (¿Cambiar a efectivo?) then (Sí)
        :Redirigir a pago en efectivo;
        detach
      else (Cancelar)
        stop
      endif
    else (Sí)
      :Solicitar autorización a Pasarela;
      if (¿Autorizada?) then (No)
        :Avisar tarjeta rechazada;
        if (¿Acción?) then (Cancelar)
          stop
        elseif (Efectivo) then
          :Redirigir a pago en efectivo;
          detach
        else (Otra tarjeta)
        endif
      else (Sí)
        :Reservar importe;
      endif
    endif
  repeat while (¿Pago autorizado?) is (No)
  ->Sí;
endif

:Activar mecanismo y dispensar producto;

if (¿Sensor detecta caída?) then (No / Atasco)
  :Reintentar una vez;
  if (¿Cae tras reintento?) then (No)
    :Devolver dinero / Anular reserva;
    :Bloquear canal y generar alerta;
    stop
  endif
endif

if (¿Pago con tarjeta?) then (Sí)
  :Confirmar cobro definitivo;
else (Efectivo)
  if (¿Saldo > Precio?) then (Sí)
    :Calcular y devolver cambio;
  endif
endif

:Decrementar stock y registrar venta;
:Evaluar umbrales de stock y cambio (Alertas);
:Cliente recoge producto y cambio;
:Volver a estado REPOSO;
stop
@enduml
```

---

## 5. Especificación detallada de casos de uso

### 5.1. Área de Compra y Venta

#### Comprar producto *(visión del cliente)*
* **Actor:** Cliente.
* **Precondición:** Máquina operativa y en reposo.
* **Postcondición:** El cliente recibe el producto y el cambio correspondiente (o se cancela la compra sin pérdida de dinero).
* **Flujo principal:**
  1. El cliente consulta el catálogo (*Consultar catálogo*).
  2. Selecciona un producto (*Seleccionar producto*).
  3. Realiza el pago (*Pagar*).
  4. La máquina procesa la entrega y registra la venta (*Vender producto*).
  5. El cliente recoge el producto y el cambio.
* **Alternativos:** Cambia de selección antes de pagar; cancela antes de la entrega (*Cancelar compra*).
* **Excepciones:** Producto agotado; pago rechazado o sin Wi-Fi; atasco en la entrega (devolución íntegra).

#### Vender producto *(visión de la máquina)*
* **Actor:** Sistema (disparado al completarse el pago).
* **Precondición:** Producto seleccionado y pago cubierto ($\text{saldo} \ge \text{precio}$ o tarjeta autorizada).
* **Postcondición:** Producto dispensado, stock actualizado, cobro confirmado y venta registrada.
* **Flujo principal:**
  1. Verifica stock y precio vigente.
  2. Dispensa el producto (*Dispensar producto*).
  3. Decrementa el stock de la ranura.
  4. Confirma el cobro definitivo y registra la venta.
  5. Si sobra dinero, devuelve el cambio (*Devolver cambio*).
  6. Comprueba niveles mínimos de stock/cambio (*Generar alertas*).
* **Excepciones:** Si el producto no cae, anula la venta, devuelve el dinero o libera la reserva de tarjeta y genera una alerta.

#### Consultar catálogo
* **Actor:** Cliente.
* **Precondición:** Máquina en servicio.
* **Postcondición:** El cliente visualiza códigos, precios y disponibilidad.
* **Flujo principal:** 1. El cliente mira el escaparate/pantalla. 2. La máquina muestra productos, precios y si hay stock.
* **Excepciones:** Si la máquina está *Fuera de servicio*, muestra aviso de avería.

#### Seleccionar producto
* **Actor:** Cliente.
* **Precondición:** Máquina en servicio.
* **Postcondición:** Producto elegido y máquina esperando el pago.
* **Flujo principal:** 1. El cliente marca el código de ranura (ej. `B3`). 2. La máquina verifica disponibilidad. 3. Muestra el precio en pantalla y solicita el pago.
* **Alternativos:** Puede cambiar de producto antes de completar el pago.
* **Excepciones:** Código inexistente o producto agotado (avisa y permite elegir otro).

#### Pagar *(abstracto)*
* **Actor:** Cliente · **Secundario:** Pasarela de pago.
* **Precondición:** Producto seleccionado.
* **Postcondición:** Importe cubierto o compra cancelada sin cobro.
* **Flujo principal:** 1. La máquina muestra los medios disponibles. 2. El cliente elige *Pagar en efectivo* o *Pagar con tarjeta*. 3. Una vez cubierto el importe, cede el control a *Vender producto*.
* **Excepciones:** Pago rechazado o cancelación por el usuario/temporizador (*Cancelar compra*).

#### Pagar en efectivo
* **Actor:** Cliente.
* **Precondición:** Producto seleccionado.
* **Postcondición:** $\text{saldo} \ge \text{precio}$, o compra cancelada con devolución del saldo.
* **Flujo principal:** 1. El cliente introduce monedas o billetes. 2. La máquina valida cada pieza y actualiza el saldo en pantalla. 3. Al alcanzar o superar el precio, activa *Dispensar producto*.
* **Alternativos:** Si $\text{saldo} > \text{precio}$, tras dispensar ejecuta *Devolver cambio*.
* **Excepciones:** Moneda/billete no válido (lo devuelve); sin cambio suficiente (avisa «Solo importe exacto» antes de aceptar dinero); inactividad $> 60\text{ s}$ (cancela y devuelve saldo).

#### Pagar con tarjeta
* **Actor:** Cliente · **Secundario:** Pasarela de pago.
* **Precondición:** Producto seleccionado y lector operativo.
* **Postcondición:** Pago autorizado y cobrado tras entrega, o anulado sin cargo.
* **Flujo principal:** 1. El cliente acerca la tarjeta/móvil. 2. La máquina comprueba la conexión Wi-Fi y envía el importe a la pasarela. 3. La pasarela autoriza (reserva). 4. Ejecuta *Dispensar producto*. 5. Confirma el cobro definitivo.
* **Excepciones:** Sin conexión Wi-Fi / *timeout* (avisa y ofrece pagar en efectivo o cancelar); tarjeta rechazada (permite reintentar con otra, pasar a efectivo o cancelar); fallo al dispensar (anula la autorización).

#### Cancelar compra
* **Actor:** Cliente / Temporizador.
* **Precondición:** Compra en curso antes de dispensar el producto.
* **Postcondición:** Saldo devuelto o reserva anulada; máquina vuelve a reposo.
* **Flujo principal:** 1. El cliente pulsa *Cancelar* (o saltan $60\text{ s}$ de inactividad). 2. La máquina devuelve el saldo introducido (*Devolver cambio*) o libera la reserva. 3. Limpia la selección y vuelve a reposo.

#### Dispensar producto
* **Actor:** Sistema.
* **Precondición:** Pago validado.
* **Postcondición:** Producto entregado en el cajetín y stock descontado.
* **Flujo principal:** 1. Activa el motor/espiral de la ranura. 2. El sensor óptico confirma que el producto ha caído. 3. Descuenta una unidad del stock.
* **Excepciones:** Atasco (el sensor no detecta caída): reintenta una vez; si vuelve a fallar, bloquea esa ranura, devuelve el dinero o anula la tarjeta y genera alerta.

#### Devolver cambio
* **Actor:** Sistema.
* **Precondición:** $\text{saldo} > \text{precio}$ tras dispensar, o compra cancelada con saldo.
* **Postcondición:** Importe devuelto y saldo a cero.
* **Flujo principal:** 1. Calcula $\text{cambio} = \text{saldo} - \text{precio}$. 2. Selecciona las monedas disponibles (de mayor a menor). 3. Expulsa las monedas y actualiza el depósito.

#### Reportar incidencia
* **Actor:** Cliente.
* **Precondición:** Fallo percibido por el cliente (producto atascado, cambio incompleto, etc.).
* **Postcondición:** Incidencia guardada con número de referencia.
* **Flujo principal:** 1. El cliente pulsa *Incidencia* y selecciona el motivo. 2. La máquina registra el aviso vinculado a la última operación y muestra un código de referencia.

---

### 5.2. Área de Explotación y Mantenimiento

#### Reponer productos
* **Actor:** Operador.
* **Precondición:** Operador autenticado (llave/PIN) en modo *Mantenimiento*.
* **Postcondición:** Stock actualizado en cada ranura.
* **Flujo principal:** 1. Se autentica. 2. Rellena las ranuras e introduce las unidades añadidas. 3. El sistema verifica que no supere la capacidad máxima y guarda.

#### Retirar recaudación
* **Actor:** Operador.
* **Precondición:** Operador autenticado en modo *Mantenimiento*.
* **Postcondición:** Caja vaciada (manteniendo el fondo de cambio) y arqueo registrado.
* **Flujo principal:** 1. Consulta en pantalla el total recaudado esperado. 2. Extrae el dinero y confirma el importe real. 3. El sistema registra el arqueo.

#### Recargar cambio
* **Actor:** Operador.
* **Precondición:** Modo *Mantenimiento*.
* **Postcondición:** Depósito de monedas actualizado.
* **Flujo principal:** 1. Introduce monedas por denominación en los tubos de cambio. 2. El sistema actualiza los contadores y reactiva el cambio si estaba agotado.

#### Configurar precios y catálogo
* **Actor:** Operador.
* **Precondición:** Modo *Mantenimiento*.
* **Postcondición:** Ranuras configuradas con producto, precio y capacidad.
* **Flujo principal:** 1. Selecciona una ranura. 2. Asigna el producto, su precio ($> 0$) y capacidad. 3. Guarda los cambios.

#### Consultar estado e inventario
* **Actor:** Operador / Técnico.
* **Precondición:** Usuario autenticado.
* **Postcondición:** Visualización del estado general de la máquina.
* **Flujo principal:** 1. Accede al panel de diagnóstico. 2. Consulta niveles de stock, monedas de cambio, recaudación y alertas/errores activos.

#### Realizar mantenimiento
* **Actor:** Técnico de mantenimiento.
* **Precondición:** Máquina *Fuera de servicio* o con alerta de avería.
* **Postcondición:** Avería resuelta y máquina operativa.
* **Flujo principal:** 1. Se autentica y revisa los fallos (*Consultar estado e inventario*). 2. Ejecuta pruebas de hardware (motores, sensor, lector). 3. Repara o sustituye el componente, limpia las alertas y vuelve a poner la máquina en servicio.

#### Generar alertas
* **Actor:** Sistema · **Secundario:** Sistema central.
* **Precondición:** Stock bajo, cambio insuficiente o fallo de hardware/entrega.
* **Postcondición:** Alerta registrada y enviada al *backoffice*.
* **Flujo principal:** 1. Detecta la anomalía. 2. Registra la alerta con fecha y tipo. 3. La envía al sistema central (o la guarda en cola si no hay Wi-Fi).