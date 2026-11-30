# Máquina expendedora

## 1. Descripción del dominio

La máquina expendedora permite al comprador adquirir productos
de manera autónoma, consultar su disponibilidad y precio,
seleccionar un medio de pago y recibir el producto adquirido.

## 2. Casos de uso iniciales del dominio

- Comprar producto.
- Consultar producto.
- Consultar precio.
- Realizar pago.
- Cancelar compra.
- Entregar producto.
- Devolver cambio.
- Comprobar stock.
- Reponer productos.
- Gestionar inventario.
- Detectar averías.
- Consultar ventas.

## 3. Identificación del actor

### Comprador

Persona que interactúa con la máquina expendedora con el objetivo
de adquirir un producto mediante el pago en efectivo o con tarjeta.

## 4. Detalle del caso de uso: Comprar

| Campo | Descripción |
|---|---|
| Actor | Comprador |
| Caso de uso | Comprar |
| Objetivo | Adquirir un producto de la máquina expendedora. |
| Precondición | La máquina se encuentra disponible. |
| Postcondición de éxito | El comprador recibe el producto y el cambio, si corresponde. |
| Postcondición de cancelación | La compra finaliza sin entregar el producto y se devuelve el importe cobrado, si corresponde. |

## 5. Diagrama del caso de uso

![Detalle del caso de uso Comprar](comprar-detallado-notas.svg)

[Código PlantUML](comprar-detallado-notas.puml)

## 6. Flujo principal

1. El comprador solicita realizar una compra.
2. El sistema presenta los productos, precios y disponibilidad.
3. El comprador selecciona el producto deseado.
4. El sistema comprueba el stock y presenta el importe.
5. El comprador selecciona el medio de pago.
6. El sistema procesa el pago.
7. El sistema confirma que el pago se ha realizado correctamente.
8. El sistema entrega el producto.
9. El sistema registra la venta y actualiza el stock.
10. El comprador recoge el producto y el cambio, si corresponde.
11. El sistema vuelve al estado disponible.

## 7. Medios de pago

### 7.1. Pago en efectivo

- El comprador introduce dinero.
- El sistema comprueba y valida el dinero introducido.
- El sistema presenta el saldo acumulado y el importe pendiente.
- El comprador completa el importe solicitado.
- El sistema comprueba la disponibilidad de cambio.
- El sistema procesa la compra y entrega el producto.
- El sistema devuelve el cambio correspondiente.

### 7.2. Pago con tarjeta

- El comprador selecciona el pago con tarjeta.
- El sistema presenta el importe que se debe abonar.
- El comprador presenta su tarjeta.
- El sistema procesa y comprueba el resultado del pago.
- Si el pago es autorizado, el sistema continúa con la compra.
- Si el pago es rechazado o cancelado, el sistema informa
  al comprador y permite reintentar o cambiar el medio de pago,
  siempre que no exista un cargo pendiente.

## 8. Flujos alternativos y excepciones

| Situación | Comportamiento del sistema |
|---|---|
| Producto agotado | Informa al comprador y permite seleccionar otro producto. |
| Importe insuficiente | Solicita completar el importe pendiente. |
| Moneda no aceptada | Devuelve la moneda y conserva el saldo anterior. |
| Cambio insuficiente | Informa al comprador y permite buscar una alternativa de pago. |
| Tarjeta rechazada | Informa del rechazo y permite reintentar el pago. |
| Pago no procesado | Comprueba el estado del cobro antes de permitir otro intento. |
| Compra cancelada | Cancela la operación y devuelve el importe correspondiente. |
| Error en la entrega | Informa de la incidencia y gestiona la devolución del importe. |
| Error en la devolución | Registra la incidencia e informa al comprador. |

## 9. Convención de colores del diagrama

| Color | Significado |
|---|---|
| 🟢 Verde | Flujo principal y operaciones realizadas correctamente. |
| 🔵 Azul | Cancelaciones solicitadas por el comprador. |
| 🔴 Rojo | Rechazos, errores e incidencias. |
| 🟡 Amarillo | Notas que detallan las interacciones entre el comprador y el sistema. |
| ⚪ Gris | Estados del sistema durante la ejecución del caso de uso. |

## 10. Alcance

El detalle se centra exclusivamente en el actor Comprador
y en la ejecución del caso de uso Comprar.

Se contemplan tanto las operaciones realizadas correctamente
como los posibles errores, rechazos y cancelaciones durante
el proceso de compra.

Las operaciones de reposición, mantenimiento, gestión del
inventario y consulta de ventas quedan fuera del alcance
de este caso de uso.