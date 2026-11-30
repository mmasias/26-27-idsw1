# Actores y casos de uso

## Diagramas de actores y casos de uso

En la actividad de identificación de actores y casos de uso únicamente se listan los casos de uso asociados a cada actor, sin relaciones de inclusión, extensión ni generalización. El sistema contempla exclusivamente dos actores activos (`Comprador` y `Tecnico`), sin inicio de sesión ni rol de usuario no autenticado.

### Comprador

![Actores y casos de uso del Comprador](src/images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoComprador.svg)

### Técnico

![Actores y casos de uso del Técnico](src/images/RUP/01-requisitos/01-actores-casos-uso/actoresCasosUsoTecnico.svg)

---

## Diagramas de contexto

Uno por actor en el que los estados no deben verse como pantallas, sino como **contextos de disponibilidad de casos de uso** (qué casos de uso son invocables en cada momento, con independencia de la interfaz física). Cada transición lleva el nombre literal de un caso de uso ya listado arriba, lo que permite verificar que no existen huecos ni transiciones huérfanas antes de detallar flujos.

### Contexto del actor `Comprador`

![Diagrama de contexto del Comprador](src/images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoComprador.svg)

- **`REPOSO`** es el estado inicial cuando la máquina está en servicio sin saldo cargado: admite `consultarCatalogo()` y `seleccionarProducto()` (que al no haber saldo **solo muestra el nombre y el precio del producto**, sin reservarlo). Introducir una moneda válida (`pagarConMonedas()`) o habilitar un método electrónico (`pagarConMetodoElectronico()`) abre `SALDO_CARGADO`.
- **`SALDO_CARGADO`** representa que el `Comprador` ya tiene monedas acumuladas (`saldo > 0`) o un método de pago electrónico habilitado: permite consultar el catálogo, seguir introduciendo monedas de forma incremental (`pagarConMonedas()`), cambiar a pago electrónico (`pagarConMetodoElectronico()`), cancelar recuperando el saldo o anulando la preautorización (`cancelarCompra()`) y **volver a introducir el código** (`seleccionarProducto()`). Si el saldo cubre el precio (o el pago electrónico es autorizado), pasa a `PAGO_COMPLETADO`; si todavía falta saldo (`saldo < precio`), muestra la cuota restante y permanece en `SALDO_CARGADO` sin reservar el producto.
- **`PAGO_COMPLETADO`** ejecuta `dispensarProducto()` y retorna a `REPOSO` si el pago fue electrónico, con monedas exactas o si ocurre un error de entrega; si el pago fue con monedas y `saldo > precio`, pasa a `CAMBIO_PENDIENTE`.
- **`CAMBIO_PENDIENTE`** ejecuta `devolverCambio()` en monedas y retorna a `REPOSO`.

### Contexto del actor `Tecnico`

![Diagrama de contexto del Técnico](src/images/RUP/01-requisitos/01-actores-casos-uso/diagramaContextoTecnico.svg)

- **`EN_SERVICIO`** es el estado operativo normal de la máquina; mediante `cambiarModoServicio()`, el `Tecnico` pasa la máquina a `EN_MANTENIMIENTO`.
- **`EN_MANTENIMIENTO`** habilita las operaciones de reposición, caja y mantenimiento (`reponerStock()`, `gestionarCatalogo()`, `gestionarMonedas()`, `consultarRegistros()`, `diagnosticarSistema()` y `resolverIncidencia()`), y permite volver a `EN_SERVICIO` mediante `cambiarModoServicio()`.

---

## Nomenclatura y consideraciones de modelado

- **Nomenclatura (`verboEntidad()`)**:
  - `consultar`, `seleccionar`, `pagar`, `dispensar`, `devolver`, `cancelar` para las operaciones del `Comprador`.
  - `cambiar`, `reponer`, `gestionar`, `consultar`, `diagnosticar`, `resolver` para las operaciones del `Tecnico`.
- **Solo dos actores, sin autenticación**: no existe un actor de usuario no autenticado ni casos de uso de inicio/cierre de sesión. Si alguien no compra ni opera el mantenimiento, no interactúa con el sistema; el `Comprador` actúa directamente sobre la máquina y el `Tecnico` opera cambiando el modo de servicio.
- **Sin actores pasivos**: se descartan entidades pasivas como `PasarelaPago`, `Sistema` o `Tiempo`. La autorización del pago electrónico se modela como condición de guarda dentro de `pagarConMetodoElectronico()`, y las políticas internas de limpieza o expiración como comportamiento interno del sistema.
- **Sin relaciones de inclusión ni extensión en la identificación**: los diagramas de actores y casos de uso se limitan a listar los casos de uso por actor; el orden y disponibilidad entre ellos se expresa en los diagramas de contexto.
- **Medios de pago admitidos**: la máquina no admite billetes; únicamente acepta monedas y métodos de pago electrónicos.
- **Alcance del detalle**: en `03-detalle-casos-uso.md` se detallan los 7 casos de uso del actor `Comprador`.
