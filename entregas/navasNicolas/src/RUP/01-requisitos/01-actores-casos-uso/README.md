<div align=right>

<sub>[Al inicio](../../../README.md) / [RUP](../../README.md) / **Actores y casos de uso** / [Priorización](../02-priorizacion/README.md) / [Detalle](../03-detalle-casos-uso/README.md)</sub>

</div>

# Actores y casos de uso

<div align=center>

|Comprador|
|:-:|
|![](../../../images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoComprador.svg)|
|<div align=right><sup><i>[Código fuente](actoresCasosUsoComprador.puml)</i></sup></div>|

|Operador|Tecnico|
|:-:|:-:|
|![](../../../images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoOperador.svg)|![](../../../images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoTecnico.svg)|
|<div align=right><sup><i>[Código fuente](actoresCasosUsoOperador.puml)</i></sup></div>|<div align=right><sup><i>[Código fuente](actoresCasosUsoTecnico.puml)</i></sup></div>|

</div>

## Diagrama de contexto

Uno por actor en el que los estados no deben ser vistos como pantallas: son contextos de disponibilidad de casos de uso (qué casos de uso son invocables en cada momento), con independencia del canal o interfaz física. Cada transición lleva el nombre literal de un caso de uso ya cerrado en el diagrama anterior.

<div align=center>

|Diagrama de contexto del actor Comprador|
|:-:|
|![](../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)|
|<div align=right><sup><i>[Código fuente](diagramaContextoComprador.puml)</i></sup></div>|

</div>

- **`REPOSO`** es el estado inicial cuando la máquina está en servicio: admite `consultarCatalogo()` (self-loop) y `seleccionarProducto()`, que abre `COMPRA_PENDIENTE` si el código es válido y tiene stock o hace self-loop en `REPOSO` si falla.
- **`COMPRA_PENDIENTE`** habilita `pagarEnEfectivo()`, `pagarConTarjeta()` y `cancelarCompra()`. Cuando el pago aún es parcial, el efectivo no es válido, falta cambio o el pago electrónico es rechazado, el caso de uso permanece en `COMPRA_PENDIENTE` (self-loop explícito).
- **`PAGO_COMPLETADO`** ejecuta `dispensarProducto()` (incluido al completar el pago) y retorna a `REPOSO`, disparando la extensión `devolverCambio()` cuando el pago fue en efectivo y el saldo supera el precio.

<div align=center>

|Diagrama de contexto del actor Operador|Diagrama de contexto del actor Tecnico|
|:-:|:-:|
|![](../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoOperador.svg)|![](../../../images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoTecnico.svg)|
|<div align=right><sup><i>[Código fuente](diagramaContextoOperador.puml)</i></sup></div>|<div align=right><sup><i>[Código fuente](diagramaContextoTecnico.puml)</i></sup></div>|

</div>

## Nomenclatura

Los casos de uso siguen la convención `verboEntidad()` de `pyCelda`:

- `consultar`, `seleccionar`, `pagar`, `dispensar`, `devolver`, `cancelar` para las operaciones del `Comprador`.
- `iniciarSesion()` y `cerrarSesion()` para el acceso del personal (`PersonalNoAutenticado` invoca `iniciarSesion()`; los roles `Operador` y `Tecnico` solo existen tras validar credenciales e invocan `cerrarSesion()`).
- `reponer`, `gestionar`, `cambiar`, `diagnosticar`, `resolver` para reposición y mantenimiento.

## Consideraciones adicionales

- **Sin actores pasivos**: siguiendo el criterio de `idsw1` (*"Un actor especifica un rol que adopta una entidad externa cuando interactúa con el sistema directamente, no en respuesta"*), se descartan entidades pasivas como `PasarelaPago`, `Sistema` o `Tiempo`. La autorización de tarjeta se modela como condición de guarda dentro de `pagarConTarjeta()`, y las políticas de expiración o limpieza de sesión como comportamiento interno del sistema, no como actores pasivos.
- **Generalización y relaciones estructurales en `Comprador`**:
  - `pagarEnEfectivo()` y `pagarConTarjeta()` especializan al caso de uso abstracto `realizarPago()`.
  - `pagarEnEfectivo()` y `pagarConTarjeta()` incorporan `dispensarProducto()` mediante `<<include>>` al completarse el pago.
  - `devolverCambio()` extiende a `dispensarProducto()` mediante `<<extend>>` bajo la condición `pago en efectivo y saldo > precio` (punto de extensión: *tras confirmar entrega*).
  - `cancelarCompra()` extiende a `realizarPago()` mediante `<<extend>>` bajo la condición `solicitud de cancelación` (punto de extensión: *durante espera de pago*).
- **Alcance del detalle**: en [`03-detalle-casos-uso/`](../03-detalle-casos-uso/README.md) se especifican únicamente los casos de uso concretos del actor **`Comprador`**.
