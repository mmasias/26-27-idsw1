# Detalle-CdU : Comprar

<div align=center>

|![](images/comprar.svg)|
|-|
|<div align=right><sup>Código fuente: [comprar.puml](modelosUML/comprar.puml)</sup></div>|

</div>

## Información del caso de uso

<div align=center>

|Atributo|Valor|
|-|-|
|**Actor**|`Comprador`|
|**Objetivo**|Adquirir un producto de la máquina expendedora mediante pago en efectivo o con tarjeta|


</div>

Desde el estado inicial `MAQUINA_DISPONIBLE`, el caso de uso contempla dos modalidades de pago diferenciadas:

- **Pago en efectivo**: el `Comprador` selecciona primero un producto y visualiza su precio para introducir monedas o billetes de forma acumulativa. Al solicitar la validación, el sistema comprueba que el efectivo sea suficiente y que exista cambio disponible; en caso contrario, rechaza la operación devolviendo el importe introducido. Una vez validado, entra en **modo saldo**, permitiendo confirmar el producto elegido o seleccionar cualquier otro de valor **igual o inferior** al saldo acreditado (entregando la diferencia como cambio al finalizar).
- **Pago con tarjeta**: el `Comprador` solicita activar el datáfono, selecciona el producto y el sistema activa el cobro por su importe exacto. Tras acercar o insertar la tarjeta, si el pago es declinado se finaliza sin cargo; si es aceptado, continua el proceso. Al no gestionarse devoluciones parciales con tarjeta, cualquier cambio posterior de producto queda restringido exclusivamente a artículos del **mismo valor exacto** que el importe cobrado.

- **Flujos alternativos o casos no ideales** Confirmada la compra, el sistema verifica las existencias del producto y supervisa la entrega mediante el sensor de caída en bandeja, realizando un reintento automático si no detecta caída en el primer intento. Ante falta de stock o persistencia de una incidencia mecánica tras el reintento, el sistema habilita la selección de un producto alternativo (aplicando las restricciones de importe propias del medio de pago utilizado) o la cancelación con devolución íntegra del saldo en efectivo o del importe cobrado en tarjeta. En cualquier estado de espera o elección, el `Comprador` puede cancelar la operación regresando a `MAQUINA_DISPONIBLE`.

## Notas de diseño y trazabilidad

- **Codificación semántica de transiciones**: las flechas verdes representan el camino de éxito; las rojas indican rechazos por reglas de negocio o incidencias físicas (efectivo insuficiente, falta de cambio, tarjeta declinada, producto agotado o fallo del sensor de caída); las azules modelan cancelaciones iniciadas por el `Comprador`.
- **Nodos de salida desacoplados**: todas las postcondiciones devuelven el sistema al estado de contexto `MAQUINA_DISPONIBLE`, declarado mediante múltiples estados de salida independientes (`*_SALIDA`) para evitar un diagrama laberinto o ruido visual.
- **Vocabulario controlado y nodos de decisión**: las transiciones describen únicamente la interacción observable Actor/Sistema mediante notas, delegando las validaciones internas y comprobaciones de hardware a nodos con condiciones de guarda entre corchetes.
