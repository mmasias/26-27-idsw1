# Máquina expendedora > comprar > Detalle

## información del artefacto

- **Proyecto**: Máquina expendedora
- **Fase RUP**: Inception (Inicio)
- **Disciplina**: Requisitos
- **Versión**: 1.0
- **Fecha**: 2026-11-30
- **Autor**: Equipo de desarrollo

## propósito

Especificación detallada del caso de uso `comprar()` mediante diagrama de estado, mostrando la conversación completa entre el Comprador y el Sistema para obtener un producto de la máquina expendedora.

## información del caso de uso

|Atributo|Valor|
|-|-|
|**Nombre**|comprar()|
|**Actor primario**|Comprador (alumno)|
|**Objetivo**|Obtener un producto de la máquina expendedora usando el saldo disponible|
|**Tipo**|Primario, esencial|
|**Nivel**|Objetivo de usuario|
|**Precondición**|La máquina dispone de saldo (monedas o tarjeta) en estado MAQUINA_CON_SALDO|
|**Postcondición exitosa**|Comprador recibe el producto y, si corresponde, el cambio. La máquina queda en MAQUINA_DISPONIBLE|
|**Postcondición de fallo**|Producto no entregado: el Comprador recupera su dinero (en monedas o reembolso a la tarjeta). La máquina queda en MAQUINA_DISPONIBLE|

## diagrama de especificación

<div align=center>

|![Caso de uso: comprar()](diagramaDeEstados.svg)|
|-|
|Código fuente: [especificacion.puml](diagramaDeEstados.puml)|

</div>

## conversación detallada

### flujo principal

|Actor|Acción|Sistema|Respuesta|
|-|-|-|-|
|**Comprador**|solicita comprar||
||**Sistema**|presenta saldo disponible|• Permite seleccionar producto<br>• Permite solicitar cambio (solo con saldo de monedas)|
|**Comprador**|selecciona producto||
||**Sistema**|entrega producto|• Si el saldo es de monedas y sobra dinero, devuelve el cambio|

### flujo alternativo: solicitar cambio

|Actor|Acción|Sistema|Respuesta|
|-|-|-|-|
|**Comprador**|solicita cambio||(solo con saldo de monedas)|
||**Sistema**|devuelve saldo|• Saldo completo en monedas|

### excepciones

|Actor|Acción|Sistema|Respuesta|
|-|-|-|-|
|**Comprador**|selecciona producto no disponible o con precio no válido para el saldo||
||**Sistema**|presenta aviso|• Producto no disponible, saldo insuficiente o precio distinto al saldo de tarjeta<br>• El saldo no cambia<br>• Permite seleccionar otro producto|
|**Comprador**|solicita devolución||(producto no entregado)|
||**Sistema**|devuelve dinero|• En monedas si el saldo era de monedas<br>• Reembolso a la tarjeta si el saldo era de tarjeta|

## estados internos del caso de uso

|Estado|Descripción|Responsabilidad|
|-|-|-|
|**EsperandoSeleccion**|Estado donde la máquina tiene saldo y espera la selección del Comprador|Sistema debe presentar el saldo y permitir seleccionar producto o solicitar cambio|
|**MostrandoAviso**|Estado donde la selección no es válida|Sistema debe presentar el motivo y volver a permitir seleccionar sin modificar el saldo|
|**EntregandoProducto**|Estado donde se entrega el producto seleccionado|Sistema debe entregar el producto y permitir solicitar devolución si no se entrega|
|**DevolviendoDinero**|Estado donde se devuelve cambio, saldo o importe|Sistema debe devolver el dinero en monedas o reembolsarlo a la tarjeta según el origen del saldo|

## reglas de la compra

### validación del precio según el origen del saldo
- **Saldo de monedas** → el precio debe ser igual o inferior al saldo; el sobrante se devuelve en monedas
- **Saldo de tarjeta** → el precio debe ser exactamente igual al saldo; no hay cambio

### una operación por compra
- Cada compra entrega un único producto y termina la operación

### monedas durante una compra con tarjeta
- No se suman al saldo de la tarjeta
- Al terminar la compra con tarjeta, forman un saldo nuevo para otra operación