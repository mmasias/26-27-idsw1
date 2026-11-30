# Actores y casos de uso

## Diagramas de actores y casos de uso

En la actividad de identificación de actores y casos de uso únicamente se listan los casos de uso asociados a cada actor, sin relaciones de inclusión, extensión ni generalización.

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
- **`COMPRA_PENDIENTE`** habilita `pagarConMonedas()`, `pagarConMetodoElectronico()` y `cancelarCompra()`. Cuando el pago aún es parcial, la moneda no es válida, falta cambio o el pago electrónico es rechazado, el caso de uso permanece en `COMPRA_PENDIENTE` (self-loop explícito).
- **`PAGO_COMPLETADO`** ejecuta `dispensarProducto()` y retorna a `REPOSO` si el pago fue electrónico, con monedas exactas o si ocurre un error de entrega; si el pago fue con monedas y `saldo > precio`, pasa a `CAMBIO_PENDIENTE`.
- **`CAMBIO_PENDIENTE`** ejecuta `devolverCambio()` en monedas y retorna a `REPOSO`.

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
- **Sin actores pasivos**: se descartan entidades pasivas como `PasarelaPago`, `Sistema` o `Tiempo`. La autorización del pago electrónico se modela como condición de guarda dentro de `pagarConMetodoElectronico()`, y las políticas de expiración o limpieza de sesión como comportamiento interno del sistema.
- **Sin relaciones de inclusión ni extensión en la identificación**: los diagramas de actores y casos de uso se limitan a listar los casos de uso por actor; el orden y disponibilidad entre ellos se expresa en los diagramas de contexto.
- **Medios de pago admitidos**: la máquina no admite billetes; únicamente acepta monedas y métodos de pago electrónicos.
- **Alcance del detalle**: en `03-detalle-casos-uso.md` se detallan los 7 casos de uso del actor `Comprador`.
