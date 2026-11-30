# Máquinas expendedoras de la universidad > Requisitos > Actores y casos de uso

## Información del artefacto

- **Proyecto**: Máquinas expendedoras de la universidad
- **Fase RUP**: Inception (Inicio)
- **Disciplina**: Requisitos
- **Actividades**: Encontrar actores y casos de uso · Detallar casos de uso
- **Versión**: 1.0
- **Fecha**: 2026-11-30
- **Autor**: Sara Vaquero Relea

## Introducción

Este documento identifica los actores que interactúan con una máquina expendedora de la universidad y sus casos de uso, describe el modelo de casos de uso como un todo (diagrama de casos de uso y diagramas de contexto por actor) y detalla cada caso de uso mediante diagramas de estados.

Vocabulario usado en los detalles:

|El actor únicamente|El sistema únicamente|
|-|-|
|introduce|permite introducir|
|selecciona|permite seleccionar|
|solicita|permite solicitar|
||presenta|

---

# 1. Encontrar actores y casos de uso

## 1.1 Actores identificados

|Actor|Tipo|Descripción|Responsabilidades principales|
|-|-|-|-|
|**Usuario**|Principal|Cualquier persona (alumno, PDI, PAS, visitante) que compra en la máquina|Seleccionar y pagar productos|
||||Cancelar una compra|
||||Reportar errores de la máquina|
|**Administrador**|Principal|Persona responsable del mantenimiento y la gestión de la máquina|Abrir y cerrar la máquina|
||||Reponer productos y cambio|
||||Recaudar el efectivo|
||||Mantener los precios|
||||Resolver los errores reportados|
|**PasarelaPago**|Secundario|Sistema externo (banco/TPV) que autoriza los pagos contactless|Autorizar o denegar cada pago contactless|

## 1.2 Casos de uso por actor

### Usuario

|Categoría|Casos de uso|
|-|-|
|**Compra**|seleccionarProducto(), pagarEnEfectivo(), pagarContactless(), cancelarCompra()|
|**Incidencias**|reportarError()|

### Administrador

|Categoría|Casos de uso|
|-|-|
|**Acceso**|abrirMaquina(), cerrarMaquina()|
|**Existencias**|reponerInventario(), reponerCambio()|
|**Efectivo**|recaudarEfectivo()|
|**Catálogo**|editarPrecios()|
|**Incidencias**|resolverErrores()|

### Descripción breve

- **seleccionarProducto()**: el Usuario elige el producto que quiere comprar.
- **pagarEnEfectivo()**: el Usuario paga con monedas o billetes y recibe el producto y el cambio.
- **pagarContactless()**: el Usuario paga con tarjeta o móvil y recibe el producto.
- **cancelarCompra()**: el Usuario anula la compra en curso y recupera el importe introducido.
- **reportarError()**: el Usuario comunica un fallo de la máquina.
- **abrirMaquina()**: el Administrador accede al interior de la máquina.
- **reponerInventario()**: el Administrador añade unidades de producto.
- **reponerCambio()**: el Administrador añade monedas para dar cambio.
- **recaudarEfectivo()**: el Administrador retira el dinero de las ventas.
- **editarPrecios()**: el Administrador modifica el precio de un producto.
- **resolverErrores()**: el Administrador marca como resueltos los errores reportados.
- **cerrarMaquina()**: el Administrador deja la máquina de nuevo disponible para los usuarios.

## 1.3 Diagrama de actores y casos de uso

<div align=center>

|![actores-casos-uso](images/actores-casos-uso.svg)|
|-|
|Código fuente: [actores-casos-uso.puml](modelosUML/actores-casos-uso.puml)|

</div>

### Relaciones

|Relación|Casos de uso|Justificación|
|-|-|-|
|Generalización|pagarProducto() ← pagarEnEfectivo(), pagarContactless()|Ambos persiguen el mismo objetivo (pagar el producto seleccionado) con conversaciones distintas. pagarProducto() es abstracto: el Usuario siempre paga de una forma concreta|
|<<extend>>|cancelarCompra() → pagarEnEfectivo(), pagarContactless()|Durante el pago el Usuario puede solicitar cancelar; la cancelación no forma parte del flujo normal del pago|

---

# 2. Describir el modelo de casos de uso como un todo

## 2.1 Diagrama de contexto > Usuario

<div align=center>

|![diagrama-contexto-usuario](images/diagrama-contexto-usuario.svg)|
|-|
|Código fuente: [diagrama-contexto-usuario.puml](modelosUML/diagrama-contexto-usuario.puml)|

</div>

|Estado|Descripción|
|-|-|
|**MAQUINA_DISPONIBLE**|La máquina está cerrada y no hay ninguna compra en curso. Es el estado inicial para el Usuario|
|**PRODUCTO_SELECCIONADO**|El Usuario ha seleccionado un producto con existencias y la máquina espera el pago|

|Transición|Origen → Destino|
|-|-|
|seleccionarProducto()|MAQUINA_DISPONIBLE → PRODUCTO_SELECCIONADO (si el producto existe y tiene existencias)|
|reportarError()|MAQUINA_DISPONIBLE → MAQUINA_DISPONIBLE|
|pagarEnEfectivo()|PRODUCTO_SELECCIONADO → MAQUINA_DISPONIBLE (pago completado) o → PRODUCTO_SELECCIONADO (pago no completado)|
|pagarContactless()|PRODUCTO_SELECCIONADO → MAQUINA_DISPONIBLE (pago completado) o → PRODUCTO_SELECCIONADO (pago no completado)|
|cancelarCompra()|PRODUCTO_SELECCIONADO → MAQUINA_DISPONIBLE|

## 2.2 Diagrama de contexto > Administrador

<div align=center>

|![diagrama-contexto-administrador](images/diagrama-contexto-administrador.svg)|
|-|
|Código fuente: [diagrama-contexto-administrador.puml](modelosUML/diagrama-contexto-administrador.puml)|

</div>

|Estado|Descripción|
|-|-|
|**MAQUINA_CERRADA**|La máquina está cerrada. Para el Usuario equivale a MAQUINA_DISPONIBLE|
|**MAQUINA_ABIERTA**|El Administrador ha accedido al interior. Mientras dura, la máquina no está disponible para los usuarios|

|Transición|Origen → Destino|
|-|-|
|abrirMaquina()|MAQUINA_CERRADA → MAQUINA_ABIERTA|
|reponerInventario(), reponerCambio(), recaudarEfectivo(), editarPrecios(), resolverErrores()|MAQUINA_ABIERTA → MAQUINA_ABIERTA|
|cerrarMaquina()|MAQUINA_ABIERTA → MAQUINA_CERRADA|

### Precondiciones visuales

- Para comprar, el Usuario siempre sigue: `MAQUINA_DISPONIBLE` → `seleccionarProducto()` → `PRODUCTO_SELECCIONADO` → `pagarEnEfectivo()` / `pagarContactless()` → `MAQUINA_DISPONIBLE`.
- Cualquier operación de mantenimiento exige antes `abrirMaquina()`, y la máquina solo vuelve a estar disponible tras `cerrarMaquina()`.

---

# 3. Detallar casos de uso

## 3.1 seleccionarProducto()

|Atributo|Valor|
|-|-|
|**Nombre**|seleccionarProducto()|
|**Actor primario**|Usuario|
|**Objetivo**|Elegir el producto que se quiere comprar|
|**Precondición**|La máquina está en MAQUINA_DISPONIBLE|
|**Postcondición de éxito**|Hay un producto con existencias seleccionado; la máquina está en PRODUCTO_SELECCIONADO|
|**Postcondición de fallo**|No hay producto seleccionado; la máquina sigue en MAQUINA_DISPONIBLE|

<div align=center>

|![seleccionarProducto](images/seleccionarProducto.svg)|
|-|
|Código fuente: [seleccionarProducto.puml](modelosUML/seleccionarProducto.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Usuario**|solicita seleccionar producto|
|**Sistema**|permite introducir código de posición|
|**Usuario**|introduce código de posición|
|**Sistema**|presenta producto y precio; permite solicitar pagar en efectivo, pagar contactless o cancelar compra|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|Código inexistente|presenta mensaje de código no válido|MAQUINA_DISPONIBLE, sin cambios|
|Posición sin existencias|presenta mensaje de producto agotado|MAQUINA_DISPONIBLE, sin cambios|

---

## 3.2 pagarEnEfectivo()

|Atributo|Valor|
|-|-|
|**Nombre**|pagarEnEfectivo()|
|**Actor primario**|Usuario|
|**Objetivo**|Pagar el producto seleccionado con monedas o billetes y recibirlo|
|**Generaliza a**|pagarProducto()|
|**Precondición**|La máquina está en PRODUCTO_SELECCIONADO|
|**Postcondición de éxito**|El Usuario recibe el producto y el cambio; las existencias disminuyen en una unidad y la recaudación aumenta en el precio; la máquina está en MAQUINA_DISPONIBLE|
|**Postcondición de fallo**|Se devuelve todo el importe introducido; no hay venta; la máquina sigue en PRODUCTO_SELECCIONADO|
|**Puntos de extensión**|El Usuario solicita cancelar compra → cancelarCompra()|
|**Requisitos especiales**|Acepta monedas de 0,05 € a 2 € y billetes de 5 € y 10 €|

<div align=center>

|![pagarEnEfectivo](images/pagarEnEfectivo.svg)|
|-|
|Código fuente: [pagarEnEfectivo.puml](modelosUML/pagarEnEfectivo.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Usuario**|solicita pagar en efectivo|
|**Sistema**|presenta precio e importe pendiente; permite introducir monedas y billetes; permite solicitar cancelar compra|
|**Usuario**|introduce moneda o billete (se repite mientras el importe acumulado sea menor que el precio)|
|**Sistema**|presenta importe pendiente|
|**Sistema**|[importe acumulado ≥ precio] entrega el producto y devuelve el cambio|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|Moneda o billete no aceptado|devuelve la moneda o billete; presenta mensaje|Sigue esperando efectivo|
|Importe mayor que el precio y cambio insuficiente|devuelve el importe acumulado; presenta mensaje de introducir importe exacto|PRODUCTO_SELECCIONADO, sin venta|
|El Usuario solicita cancelar compra|<<extend>> cancelarCompra()|MAQUINA_DISPONIBLE, sin venta|

---

## 3.3 pagarContactless()

|Atributo|Valor|
|-|-|
|**Nombre**|pagarContactless()|
|**Actor primario**|Usuario|
|**Actor secundario**|PasarelaPago|
|**Objetivo**|Pagar el producto seleccionado con tarjeta o móvil y recibirlo|
|**Generaliza a**|pagarProducto()|
|**Precondición**|La máquina está en PRODUCTO_SELECCIONADO|
|**Postcondición de éxito**|El Usuario recibe el producto; las existencias disminuyen en una unidad; el cobro queda autorizado por la PasarelaPago; la máquina está en MAQUINA_DISPONIBLE|
|**Postcondición de fallo**|No se cobra nada; no hay venta; la máquina sigue en PRODUCTO_SELECCIONADO|
|**Puntos de extensión**|El Usuario solicita cancelar compra → cancelarCompra()|
|**Requisitos especiales**|Si la PasarelaPago no responde en 15 segundos, el pago se considera no disponible|

<div align=center>

|![pagarContactless](images/pagarContactless.svg)|
|-|
|Código fuente: [pagarContactless.puml](modelosUML/pagarContactless.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Usuario**|solicita pagar contactless|
|**Sistema**|presenta precio; permite presentar tarjeta o móvil; permite solicitar cancelar compra|
|**Usuario**|presenta tarjeta o móvil|
|**Sistema**|solicita autorización del cobro a PasarelaPago|
|**PasarelaPago**|autoriza el pago|
|**Sistema**|presenta mensaje de pago aceptado; entrega el producto|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|PasarelaPago deniega el pago|presenta mensaje de pago denegado|PRODUCTO_SELECCIONADO; el Usuario puede pagar en efectivo|
|PasarelaPago no responde|presenta mensaje de pago contactless no disponible|PRODUCTO_SELECCIONADO; el Usuario puede pagar en efectivo|
|El Usuario solicita cancelar compra|<<extend>> cancelarCompra()|MAQUINA_DISPONIBLE, sin venta|

---

## 3.4 cancelarCompra()

|Atributo|Valor|
|-|-|
|**Nombre**|cancelarCompra()|
|**Actor primario**|Usuario|
|**Objetivo**|Anular la compra en curso y recuperar el importe introducido|
|**Extiende a**|pagarEnEfectivo(), pagarContactless()|
|**Precondición**|La máquina está en PRODUCTO_SELECCIONADO y el producto no se ha entregado|
|**Postcondición de éxito**|Se devuelve el importe acumulado (si lo hay); no hay producto seleccionado; la máquina está en MAQUINA_DISPONIBLE|
|**Postcondición de fallo**|N/A: caso de uso sin condiciones de fallo|

<div align=center>

|![cancelarCompra](images/cancelarCompra.svg)|
|-|
|Código fuente: [cancelarCompra.puml](modelosUML/cancelarCompra.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Usuario**|solicita cancelar compra|
|**Sistema**|[importe acumulado > 0] devuelve el importe acumulado|
|**Sistema**|presenta mensaje de compra cancelada|

---

## 3.5 reportarError()

|Atributo|Valor|
|-|-|
|**Nombre**|reportarError()|
|**Actor primario**|Usuario|
|**Objetivo**|Comunicar un fallo de la máquina para que el Administrador lo resuelva|
|**Precondición**|La máquina está en MAQUINA_DISPONIBLE|
|**Postcondición de éxito**|Queda un error pendiente con su tipo, fecha y descripción|
|**Postcondición de fallo**|No se registra ningún error|

<div align=center>

|![reportarError](images/reportarError.svg)|
|-|
|Código fuente: [reportarError.puml](modelosUML/reportarError.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Usuario**|solicita reportar error|
|**Sistema**|permite seleccionar tipo de error; permite introducir descripción; permite solicitar enviar o cancelar|
|**Usuario**|selecciona tipo de error; introduce descripción (opcional); solicita enviar|
|**Sistema**|presenta mensaje de error reportado|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|Tipo "otro" sin descripción|presenta mensaje de descripción obligatoria|Sin cambios|
|El Usuario solicita cancelar|—|Sin cambios|

---

## 3.6 abrirMaquina()

|Atributo|Valor|
|-|-|
|**Nombre**|abrirMaquina()|
|**Actor primario**|Administrador|
|**Objetivo**|Acceder al interior de la máquina para hacer tareas de mantenimiento|
|**Precondición**|La máquina está en MAQUINA_CERRADA y no hay ninguna compra en curso|
|**Postcondición de éxito**|La máquina está en MAQUINA_ABIERTA y no admite compras|
|**Postcondición de fallo**|La máquina sigue en MAQUINA_CERRADA|
|**Requisitos especiales**|Tras 3 códigos no válidos seguidos, el acceso se bloquea durante 15 minutos|

<div align=center>

|![abrirMaquina](images/abrirMaquina.svg)|
|-|
|Código fuente: [abrirMaquina.puml](modelosUML/abrirMaquina.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Administrador**|solicita abrir máquina|
|**Sistema**|permite introducir código de acceso|
|**Administrador**|introduce código de acceso|
|**Sistema**|permite el acceso al interior; presenta resumen de la máquina (existencias, recaudación, cambio, errores pendientes)|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|Código no válido (menos de 3 intentos)|presenta mensaje de código no válido|Vuelve a pedir el código|
|Tercer código no válido|presenta mensaje de acceso bloqueado|MAQUINA_CERRADA|

---

## 3.7 reponerInventario()

|Atributo|Valor|
|-|-|
|**Nombre**|reponerInventario()|
|**Actor primario**|Administrador|
|**Objetivo**|Registrar las unidades de producto añadidas a cada posición|
|**Precondición**|La máquina está en MAQUINA_ABIERTA|
|**Postcondición de éxito**|Las existencias de cada posición repuesta aumentan en las unidades introducidas|
|**Postcondición de fallo**|Las existencias no cambian|

<div align=center>

|![reponerInventario](images/reponerInventario.svg)|
|-|
|Código fuente: [reponerInventario.puml](modelosUML/reponerInventario.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Administrador**|solicita reponer inventario|
|**Sistema**|presenta producto, existencias y capacidad por posición; permite introducir unidades añadidas; permite solicitar guardar|
|**Administrador**|introduce unidades añadidas por posición; solicita guardar|
|**Sistema**|presenta existencias actualizadas|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|Alguna posición supera su capacidad o hay unidades negativas|presenta mensaje con la posición no válida|Sin cambios|

---

## 3.8 reponerCambio()

|Atributo|Valor|
|-|-|
|**Nombre**|reponerCambio()|
|**Actor primario**|Administrador|
|**Objetivo**|Registrar las monedas añadidas para dar cambio|
|**Precondición**|La máquina está en MAQUINA_ABIERTA|
|**Postcondición de éxito**|El cambio disponible aumenta en las monedas introducidas|
|**Postcondición de fallo**|El cambio disponible no cambia|

<div align=center>

|![reponerCambio](images/reponerCambio.svg)|
|-|
|Código fuente: [reponerCambio.puml](modelosUML/reponerCambio.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Administrador**|solicita reponer cambio|
|**Sistema**|presenta monedas disponibles y capacidad por valor; permite introducir monedas añadidas; permite solicitar guardar|
|**Administrador**|introduce monedas añadidas por valor; solicita guardar|
|**Sistema**|presenta cambio disponible actualizado|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|Cantidad negativa o capacidad superada|presenta mensaje con el valor no válido|Sin cambios|

---

## 3.9 recaudarEfectivo()

|Atributo|Valor|
|-|-|
|**Nombre**|recaudarEfectivo()|
|**Actor primario**|Administrador|
|**Objetivo**|Retirar el dinero de las ventas en efectivo|
|**Precondición**|La máquina está en MAQUINA_ABIERTA|
|**Postcondición de éxito**|Queda registrada la recaudación retirada y la recaudación de la máquina vuelve a cero|
|**Postcondición de fallo**|La recaudación no cambia|

<div align=center>

|![recaudarEfectivo](images/recaudarEfectivo.svg)|
|-|
|Código fuente: [recaudarEfectivo.puml](modelosUML/recaudarEfectivo.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Administrador**|solicita recaudar efectivo|
|**Sistema**|presenta importe de la recaudación; permite solicitar confirmar recaudación o cancelar|
|**Administrador**|solicita confirmar recaudación|
|**Sistema**|presenta importe recaudado y recaudación a cero|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|Recaudación igual a cero|presenta mensaje de no hay efectivo que recaudar|Sin cambios|
|El Administrador solicita cancelar|—|Sin cambios|

---

## 3.10 editarPrecios()

|Atributo|Valor|
|-|-|
|**Nombre**|editarPrecios()|
|**Actor primario**|Administrador|
|**Objetivo**|Modificar el precio de un producto|
|**Precondición**|La máquina está en MAQUINA_ABIERTA|
|**Postcondición de éxito**|El producto seleccionado tiene el precio nuevo|
|**Postcondición de fallo**|Los precios no cambian|

<div align=center>

|![editarPrecios](images/editarPrecios.svg)|
|-|
|Código fuente: [editarPrecios.puml](modelosUML/editarPrecios.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Administrador**|solicita editar precios|
|**Sistema**|presenta posiciones con producto y precio; permite seleccionar posición e introducir precio nuevo; permite solicitar guardar|
|**Administrador**|selecciona posición; introduce precio nuevo; solicita guardar|
|**Sistema**|presenta posición con el precio nuevo|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|Precio menor o igual que cero o no múltiplo de 0,05 €|presenta mensaje de precio no válido|Sin cambios|

---

## 3.11 resolverErrores()

|Atributo|Valor|
|-|-|
|**Nombre**|resolverErrores()|
|**Actor primario**|Administrador|
|**Objetivo**|Marcar como resueltos los errores reportados por los usuarios|
|**Precondición**|La máquina está en MAQUINA_ABIERTA|
|**Postcondición de éxito**|Los errores seleccionados quedan resueltos|
|**Postcondición de fallo**|Los errores no cambian|

<div align=center>

|![resolverErrores](images/resolverErrores.svg)|
|-|
|Código fuente: [resolverErrores.puml](modelosUML/resolverErrores.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Administrador**|solicita resolver errores|
|**Sistema**|presenta errores pendientes con tipo, fecha y descripción; permite seleccionar errores; permite solicitar marcar como resueltos o cancelar|
|**Administrador**|selecciona errores; solicita marcar como resueltos|
|**Sistema**|presenta errores pendientes actualizados|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|No hay errores pendientes|presenta mensaje de no hay errores pendientes|Sin cambios|
|El Administrador solicita cancelar|—|Sin cambios|

---

## 3.12 cerrarMaquina()

|Atributo|Valor|
|-|-|
|**Nombre**|cerrarMaquina()|
|**Actor primario**|Administrador|
|**Objetivo**|Terminar el mantenimiento y dejar la máquina disponible para los usuarios|
|**Precondición**|La máquina está en MAQUINA_ABIERTA|
|**Postcondición de éxito**|La máquina está en MAQUINA_CERRADA (MAQUINA_DISPONIBLE para el Usuario)|
|**Postcondición de fallo**|La máquina sigue en MAQUINA_ABIERTA|

<div align=center>

|![cerrarMaquina](images/cerrarMaquina.svg)|
|-|
|Código fuente: [cerrarMaquina.puml](modelosUML/cerrarMaquina.puml)|

</div>

**Flujo principal**

|Actor|Acción|
|-|-|
|**Administrador**|solicita cerrar máquina|
|**Sistema**|presenta resumen de la sesión (unidades repuestas, cambio repuesto, importe recaudado, errores resueltos)|

**Flujos alternativos**

|Condición|Sistema|Resultado|
|-|-|-|
|Puerta abierta|presenta mensaje de puerta abierta|MAQUINA_ABIERTA|

---

## Referencias

- [Temario IdSw1](https://github.com/mmasias/idsw1/blob/main/README.md)
- [Encontrar actores y casos de uso](https://github.com/mmasias/idsw1/blob/main/temario/contenidos/00006-CdU.eAyCdU.md)
- [Detallar casos de uso](https://github.com/mmasias/idsw1/blob/main/temario/contenidos/00008-Cdu.dCdU.md)
