# Reto 003 · Expendedoras

**Alumno:** Héctor Ares

Casos de uso de una persona que compra comida en las máquinas expendedoras de la planta -2. Las máquinas aceptan **monedas** y **tarjeta**.

## Diagrama

<div align=center>

![Diagrama de casos de uso del comprador](diagramaCasosDeUso.svg)

</div>

## ¿Quién usa la máquina?

| Actor | ¿Quién es? |
|-|-|
| **Comprador** | La persona que quiere comprar algo. Es el actor principal. |
| **Sistema de pago con tarjeta** | El banco, que dice si un pago con tarjeta se acepta o no. Solo participa cuando se paga con tarjeta. |

## Resumen de los casos de uso

| Código | Caso de uso | En pocas palabras |
|-|-|-|
| CU-01 | Consultar productos | Ver qué hay, cuánto cuesta y si queda. |
| CU-02 | **Comprar producto** | El caso principal: elegir, pagar y llevarse el producto. |
| CU-03 | Seleccionar producto | Marcar el código del producto que se quiere. |
| CU-04 | Realizar pago | Pagar el producto (con monedas o con tarjeta). |
| CU-05 | Pagar con monedas | Meter monedas hasta llegar al precio. |
| CU-06 | Pagar con tarjeta | Pasar la tarjeta y esperar a que el banco lo acepte. |
| CU-07 | Recibir cambio | Devolver las monedas que sobran. |
| CU-08 | Cancelar compra | Echarse atrás y recuperar el dinero. |
| CU-09 | Recibir producto | La máquina suelta el producto y el comprador lo recoge. |

### ¿Cómo se relacionan?

- **Comprar producto** siempre incluye tres pasos: *seleccionar producto*, *realizar pago* y *recibir producto*. En el diagrama es la flecha `«include»`.
- **Realizar pago** se puede hacer de dos formas: *con monedas* o *con tarjeta*. En el diagrama son las flechas con triángulo.
- Algunos casos solo ocurren a veces. En el diagrama son las flechas `«extend»`:
  - **Recibir cambio**, solo si se ha metido más dinero del necesario.
  - **Cancelar compra**, solo si el comprador se arrepiente o tarda demasiado.

## Detalle de cada caso de uso

### CU-01 · Consultar productos

- **Objetivo:** saber qué se puede comprar.
- **Antes:** la máquina está encendida.
- **Pasos:**
  1. El comprador mira la máquina o marca un código.
  2. La máquina enseña el nombre, el precio y si queda.
- **Si algo cambia:**
  - Si no queda, la máquina muestra **"AGOTADO"**.
- **Después:** no cambia nada en la máquina.

### CU-02 · Comprar producto

- **Objetivo:** que el comprador se lleve el producto que ha pagado.
- **Antes:** la máquina funciona y tiene productos.
- **Pasos:**
  1. El comprador elige un producto (**CU-03**).
  2. La máquina muestra el precio.
  3. El comprador paga con monedas o con tarjeta (**CU-04**).
  4. La máquina confirma el pago.
  5. La máquina suelta el producto (**CU-09**).
  6. Si hace falta, la máquina devuelve el cambio (**CU-07**).
  7. La máquina muestra "Gracias por su compra".
- **Si algo cambia:**
  - **El producto está agotado o el código no existe:** la máquina avisa y pide elegir otro.
  - **El comprador cancela antes de recibir el producto:** se recupera el dinero (**CU-08**).
  - **El comprador no hace nada durante 60 segundos:** la compra se cancela sola (**CU-08**).
  - **El producto se queda atascado:** la máquina devuelve el dinero y apunta el fallo.
- **Después:**
  - Si sale bien, hay un producto menos y la venta queda guardada.
  - Si sale mal, el comprador recupera su dinero.

### CU-03 · Seleccionar producto

- **Pasos:**
  1. El comprador marca el código del producto.
  2. La máquina comprueba que el código existe y que queda producto.
  3. La máquina muestra el producto y su precio.
- **Si algo cambia:** igual que en CU-02, cuando el producto está agotado o el código no existe.

### CU-04 · Realizar pago

Es un caso general. En la práctica siempre se hace de una de estas dos formas: **CU-05** (monedas) o **CU-06** (tarjeta).

### CU-05 · Pagar con monedas

- **Antes:** el comprador ya ha elegido un producto.
- **Pasos:**
  1. El comprador mete una moneda.
  2. La máquina comprueba que la moneda es válida.
  3. La máquina suma el dinero y enseña cuánto falta.
  4. Se repite hasta llegar al precio.
  5. Si sobra dinero, se pasa a **CU-07** (Recibir cambio).
- **Si algo cambia:**
  - **Moneda falsa o no aceptada:** la máquina la devuelve.
  - **La máquina no tiene cambio:** muestra **"Introduzca importe exacto"** y devuelve las monedas.
  - **El comprador cancela:** se le devuelve todo (**CU-08**).
- **Después:** el producto está pagado.

### CU-06 · Pagar con tarjeta

- **Antes:** el comprador ya ha elegido un producto.
- **Pasos:**
  1. El comprador elige pagar con tarjeta.
  2. La máquina enseña el importe y activa el lector.
  3. El comprador acerca o mete la tarjeta.
  4. La máquina pregunta al banco.
  5. El banco acepta el pago.
  6. La máquina muestra **"Pago aprobado"**.
- **Si algo cambia:**
  - **La tarjeta no se lee bien:** se pide intentarlo otra vez. Después de 3 intentos se cancela.
  - **Se necesita el PIN:** el comprador lo escribe y se sigue.
  - **El banco rechaza el pago:** se muestra **"Pago rechazado"** y se puede pagar con monedas o cancelar.
  - **No hay conexión con el banco:** se avisa y se ofrece pagar con monedas.
  - **El producto se atasca después de cobrar:** la máquina anula el cobro.
- **Después:** el pago está hecho y guardado.

### CU-07 · Recibir cambio

- **Cuándo pasa:** cuando se ha metido más dinero del que cuesta el producto.
- **Pasos:**
  1. La máquina calcula lo que sobra.
  2. La máquina elige qué monedas devolver.
  3. La máquina devuelve las monedas por la bandeja.
- **Si algo cambia:**
  - **No hay monedas para dar el cambio exacto:** no se hace la venta y se devuelve el dinero.

### CU-08 · Cancelar compra

- **Cuándo pasa:** cuando el comprador pulsa "Cancelar" o tarda demasiado, y siempre antes de recibir el producto.
- **Pasos:**
  1. El comprador pulsa **"Cancelar"**.
  2. Si había metido monedas, la máquina se las devuelve.
  3. Si había pagado con tarjeta, la máquina anula el cobro.
  4. La máquina vuelve a la pantalla de inicio.
- **Después:** no hay venta y el comprador tiene su dinero.

### CU-09 · Recibir producto

- **Pasos:**
  1. La máquina suelta el producto elegido.
  2. Un sensor comprueba que ha caído.
  3. El comprador lo recoge de la bandeja.
- **Si algo cambia:**
  - **El sensor no detecta el producto:** la máquina devuelve el dinero (ver CU-02).

## Otras condiciones a tener en cuenta

- El pago con tarjeta no debería tardar más de 10 segundos.
- Si nadie toca la máquina en 60 segundos, la compra se cancela y se devuelve el dinero.
- La máquina no guarda los datos de las tarjetas.
- La pantalla siempre muestra cuánto dinero se ha metido y qué está pasando.
- Cada venta se guarda con la fecha, el producto, la forma de pago y el importe.
