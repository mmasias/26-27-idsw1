# Entrega 003 · Detalle del caso de uso `comprar()`

**Sistema:** máquina expendedora de la universidad
**Actor:** Comprador (alumno)

## Diagrama de estados

<div align=center>

|![](comprar-estados.svg)|
|-|
|<div align=right><sup>Código fuente: [comprar-estados.puml](comprar-estados.puml)</sup></div>|

</div>

## Lo que recoge el diagrama

|#|Hecho|
|-|-|
|H1|El caso de uso empieza cuando el Sistema ha verificado que hay saldo (`SALDO_DISPONIBLE`)|
|H2|Los métodos de pago no son casos de uso. Pagar con tarjeta (el importe de un producto) o introducir efectivo solo hace que el Sistema verifique que hay saldo|
|H3|El Sistema presenta el saldo y bifurca según su origen: tarjeta o efectivo|
|H4|Saldo de tarjeta: solo se puede comprar el producto pagado u otro del mismo precio. Un producto de precio distinto, más barato o más caro, no se permite y el saldo se conserva|
|H5|Saldo en efectivo: hace falta un producto seleccionado, antes o después de introducir la primera moneda|
|H6|Saldo en efectivo menor que el precio: el Sistema presenta lo que falta y espera más dinero. Con cada moneda vuelve a verificar el saldo (bucle)|
|H7|Saldo en efectivo igual al precio: el Sistema entrega el producto automáticamente|
|H8|Saldo en efectivo mayor que el precio: el Sistema entrega el producto automáticamente y después el cambio|
|H9|Cancelar no es un caso de uso aparte: forma parte de `comprar()`. En cualquier espera, el Comprador puede solicitar cancelar y el Sistema devuelve el efectivo o reembolsa el pago a la tarjeta|
|H10|Con compra o cancelación se termina en `MAQUINA_DISPONIBLE`, con el saldo a cero. Con un producto no permitido (tarjeta) se vuelve a `SALDO_DISPONIBLE`|

## Lectura del diagrama

El diagrama se lee de arriba abajo, con la tarjeta a la izquierda y el efectivo a la derecha. Cada transición indica lo que hace cada participante: **Sistema** presenta, permite o entrega; **Comprador** selecciona, introduce o solicita.

### Colores

La leyenda está en el propio diagrama.

|Color|Significado|
|-|-|
|verde|el caso de uso avanza o entrega el producto|
|rojo|termina sin compra (precio no admitido o cancelación)|
|azul (trazo grueso)|iteración: se repite con cada moneda|

### Entrada

Se entra a `comprar()` desde `SALDO_DISPONIBLE` cuando se cumple `[saldo verificado]`. `SALDO_DISPONIBLE` está fuera del recuadro porque es el estado de la máquina desde el que se puede empezar el caso de uso, no parte de él: obtener el saldo ocurre antes. El rechazo de una tarjeta sin fondos queda fuera de `comprar()`, porque sin saldo verificado el caso de uso no empieza.

### Rombos (`<<choice>>`)

Cada rombo muestra todas sus salidas, con condiciones que no se solapan.

|Rombo|Pregunta|Salidas|
|-|-|-|
|`origen`|¿De dónde viene el saldo?|tarjeta / efectivo|
|`cPrecio`|¿El precio coincide con el saldo de tarjeta?|igual / distinto|
|`cProducto`|¿Hay ya un producto seleccionado?|sí / no|
|`cSaldo`|¿El saldo en efectivo cubre el precio?|igual / mayor / menor|

### Estados vacíos

Son las esperas del Sistema: ha presentado algo y espera al Comprador. Desde todas se puede cancelar.

|Estado|El Sistema espera|
|-|-|
|`SolicitandoProductoTarjeta`|la selección de un producto (saldo de tarjeta)|
|`SolicitandoProductoEfectivo`|la selección de un producto (saldo en efectivo)|
|`SolicitandoDinero`|la siguiente moneda|

### El bucle (en azul)

`cSaldo` → `SolicitandoDinero` → `cSaldo`. Cada moneda hace que el Sistema verifique el saldo otra vez.

Ejemplo: con un producto de 1,50 € y monedas de 0,50 €, el saldo se verifica tres veces (0,50 €, 1,00 € y 1,50 €). En la tercera, el saldo es igual al precio y el producto se entrega automáticamente. Si se introduce de más (por ejemplo, una moneda de 2 € cuando faltan 0,50 €), se entrega el producto y después el cambio.

### Cancelar

No es un caso de uso. Es una salida roja desde cada estado de espera: el efectivo se devuelve y el pago con tarjeta se reembolsa.

### Salidas de `comprar()`

|Salida|Color|Destino|
|-|-|-|
|Producto entregado (y cambio, si procede)|verde|`MAQUINA_DISPONIBLE`|
|Compra cancelada; saldo devuelto o reembolsado|rojo|`MAQUINA_DISPONIBLE`|
|Producto de precio distinto del saldo de tarjeta; saldo conservado|rojo|`SALDO_DISPONIBLE`|

`SALDO_DISPONIBLE` aparece dos veces (arriba y abajo) para que el diagrama se lea de arriba abajo, pero es el mismo estado.

## Precondición y postcondiciones

|Campo|Valor|
|-|-|
|Precondición|El Sistema ha verificado que hay saldo (`SALDO_DISPONIBLE`), obtenido con tarjeta o en efectivo|
|Garantía mínima|Si no se entrega el producto, el saldo se conserva o, si se cancela, se devuelve íntegro: el efectivo, al Comprador; el pago con tarjeta, reembolsado a la tarjeta|
|Garantía de éxito|El Comprador recibe el producto y, si el saldo en efectivo superaba el precio, el cambio exacto. El saldo queda a cero|