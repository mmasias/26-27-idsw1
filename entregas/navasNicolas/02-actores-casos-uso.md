# Actores y casos de uso

## Diagramas de actores y casos de uso

### Comprador

![Actores y casos de uso del Comprador](src/images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoComprador.svg)

### Operador

![Actores y casos de uso del Operador](src/images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoOperador.svg)

### Técnico

![Actores y casos de uso del Técnico](src/images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoTecnico.svg)

---

## Diagramas de contexto

Cada diagrama representa los contextos de disponibilidad de casos de uso por actor (qué casos de uso son invocables en cada momento, independientemente de la interfaz física). Cada transición lleva el nombre literal de un caso de uso del catálogo anterior.

### Contexto del actor `Comprador`

![Diagrama de contexto del Comprador](src/images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)

- **`REPOSO`** es el estado inicial cuando la máquina está en servicio: admite `consultarCatalogo()` (self-loop) y `seleccionarProducto()`, que abre `COMPRA_PENDIENTE` si el código es válido y tiene stock o hace self-loop en `REPOSO` si falla.
- **`COMPRA_PENDIENTE`** habilita `pagarEnEfectivo()`, `pagarConTarjeta()` y `cancelarCompra()`. Cuando el pago aún es parcial, el efectivo no es válido, falta cambio o el pago electrónico es rechazado, el caso de uso permanece en `COMPRA_PENDIENTE` (self-loop explícito).
- **`PAGO_COMPLETADO`** ejecuta `dispensarProducto()` (incluido al completar el pago) y retorna a `REPOSO`, disparando la extensión `devolverCambio()` cuando el pago fue en efectivo y el saldo supera el precio.

### Contexto del actor `Operador`

![Diagrama de contexto del Operador](src/images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoOperador.svg)

### Contexto del actor `Tecnico`

![Diagrama de contexto del Técnico](src/images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoTecnico.svg)

---

## Nomenclatura y consideraciones de modelado

- **Nomenclatura (`verboEntidad()`)**:
  - `consultar`, `seleccionar`, `pagar`, `dispensar`, `devolver`, `cancelar` para las operaciones del `Comprador`.
  - `iniciarSesion()` y `cerrarSesion()` para el acceso del personal (`PersonalNoAutenticado` invoca `iniciarSesion()`; los roles `Operador` y `Tecnico` solo existen tras validar credenciales e invocan `cerrarSesion()`).
  - `reponer`, `gestionar`, `cambiar`, `diagnosticar`, `resolver` para reposición y mantenimiento.
- **Sin actores pasivos**: se descartan entidades pasivas como `PasarelaPago`, `Sistema` o `Tiempo`. La autorización de tarjeta se modela como condición de guarda dentro de `pagarConTarjeta()`, y las políticas de expiración o limpieza de sesión como comportamiento interno del sistema.
- **Generalización y relaciones estructurales en `Comprador`**:
  - `pagarEnEfectivo()` y `pagarConTarjeta()` especializan al caso de uso abstracto `realizarPago()`.
  - `pagarEnEfectivo()` y `pagarConTarjeta()` incorporan `dispensarProducto()` mediante `<<include>>` al completarse el pago.
  - `devolverCambio()` extiende a `dispensarProducto()` mediante `<<extend>>` bajo la condición `pago en efectivo y saldo > precio` (punto de extensión: *tras confirmar entrega*).
  - `cancelarCompra()` extiende a `realizarPago()` mediante `<<extend>>` bajo la condición `solicitud de cancelación` (punto de extensión: *durante espera de pago*).
- **Alcance del detalle**: en `04-detalle-casos-uso.md` se detallan los 7 casos de uso concretos del actor `Comprador`.
