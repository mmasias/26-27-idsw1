# Máquina Expendedora

## Información del caso de uso

| Atributo | Valor |
| - | - |
| **Nombre** | `comprar()` |
| **Actor primario** | Comprador |
| **Objetivo** | Adquirir un producto disponible en la máquina expendedora mediante efectivo, tarjeta o NFC |
| **Tipo** | Primario, esencial |
| **Nivel** | Objetivo de usuario |
| **Precondición** | El sistema se encuentra en estado `MAQUINA_DISPONIBLE` |
| **Postcondición exitosa** | El producto es entregado al Comprador, se entrega el cambio si aplica y el sistema regresa al estado `MAQUINA_DISPONIBLE` |
| **Postcondición de fallo** | No se entrega producto, se devuelve el importe introducido (si aplica) y el sistema regresa al estado `MAQUINA_DISPONIBLE` |

## Diagrama de especificación

<div align=center>

| ![Caso de uso: comprar()](/entregas/bejarGabriel/RUP/images/DE-maquina-expendedora.svg) |
| - |
| Código fuente: [comprar.puml](/entregas/bejarGabriel/RUP/detalle/caso-de-uso-comprar.puml) |

</div>

## Conversación detallada

### Flujo principal (Happy Path — Verde)

| Actor | Acción | Sistema | Respuesta |
| - | - | - | - |
| | | **Sistema** | presenta catálogo de productos con precios y métodos de pago disponibles (efectivo, tarjeta, NFC); permite solicitar método de pago, solicitar producto, solicitar idioma o solicitar contacto |
| **Comprador** | solicita método de pago | | |
| | | **Sistema** | presenta método de pago seleccionado; permite solicitar producto o solicitar cancelar |
| **Comprador** | solicita producto | | |
| | | **Sistema** | evalúa disponibilidad de stock; al haber existencias, presenta producto seleccionado e importe; permite introducir pago según el método seleccionado o solicitar cancelar |
| **Comprador** | introduce pago | | |
| | | **Sistema** | evalúa el pago; al ser aceptado, entrega el producto y entrega cambio (si aplica) |

### Flujos alternativos

- **Selección directa de producto**: Desde el estado inicial, el Comprador solicita directamente un producto. El Sistema evalúa el stock; si hay existencias, presenta el producto e importe y permite introducir efectivo, solicitar otro método de pago (tarjeta o NFC) o solicitar cancelar. Si solicita tarjeta o NFC, el Sistema presenta el método seleccionado y permite introducir el pago o solicitar cancelar.
- **Cancelación de compra**: Tras seleccionar método de pago o producto, el Comprador solicita cancelar. El Sistema devuelve el importe introducido (si aplica) y finaliza el caso de uso.
- **Cambio de idioma**: Desde el estado inicial, el Comprador solicita abrir idiomas. El Sistema presenta los idiomas disponibles y permite solicitar un idioma o solicitar cancelar para regresar al estado inicial.
- **Consulta de contacto**: Desde el estado inicial, el Comprador solicita abrir contacto. El Sistema presenta la información de contacto y permite solicitar cancelar para regresar al estado inicial.

### Flujos de rechazo

- **Producto sin stock**: Al evaluar un producto solicitado sin existencias, el Sistema presenta aviso de producto sin stock y finaliza el caso de uso.
- **Pago rechazado**: Al evaluar el pago, si no es autorizado, el Sistema presenta aviso de pago rechazado y finaliza el caso de uso.
- **Sin cambio disponible**: Al evaluar un pago en efectivo que requiere cambio y no hay disponibilidad, el Sistema presenta aviso de falta de cambio, devuelve el importe introducido y finaliza el caso de uso.

## Estados internos del caso de uso

| Estado | Descripción | Responsabilidad del Sistema |
| - | - | - |
| **EsperandoSeleccion** | Estado inicial de la conversación | Presentar oferta, métodos de pago y opciones auxiliares (idioma y contacto) |
| **IdiomasAbierto** | Consulta y selección de idioma | Presentar idiomas disponibles y aplicar el seleccionado |
| **ContactoAbierto** | Consulta de información de contacto | Presentar datos de soporte |
| **MetodoSeleccionado** | Método de pago elegido antes del producto | Mantener el método activo y permitir solicitar producto o cancelar |
| **ProductoSinMetodo** | Producto elegido directamente sin método previo | Presentar importe y permitir introducir efectivo, solicitar tarjeta/NFC o cancelar |
| **ListoParaPagar** | Producto y método de pago definidos | Presentar importe y permitir introducir pago o cancelar |
| **Decisiones** | Evaluaciones internas del sistema | Verificar disponibilidad de stock y validar el resultado del pago y disponibilidad de cambio |

## Requisitos no funcionales

- **Tiempo de respuesta**: El sistema debe responder y gestionar los tiempos de espera de forma adecuada según el estado en el que se encuentre la operación (selección, validación de pago o inactividad).
- **Precisión**: Exactitud del 100% en el cálculo del importe introducido y del cambio devuelto.

## Vocabulario utilizado

- **Comprador**: `solicita`, `introduce`.
- **Sistema**: `presenta`, `permite solicitar`, `permite introducir`, `entrega`, `devuelve`.