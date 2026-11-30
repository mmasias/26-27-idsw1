# Máquina Expendedora

## Actores

- **Comprador:** persona que compra un producto.
- **Admin:** responsable de la máquina, que también puede comprar.

## Caso de uso: comprar Producto ()

- **Actores:** Comprador y Admin.
- **Precondición:** la máquina está *Disponible*, es decir, tiene stock.
- **Postcondición:** el actor tiene el producto y el cambio, el stock baja en una unidad y la venta queda registrada.

**Flujo principal**

1. El actor selecciona un producto y la máquina muestra el precio.
2. El actor introduce dinero hasta que el crédito llega al precio.
3. La máquina dispensa el producto.
4. Si sobra crédito, la máquina devuelve el cambio.

**Alternativas**

- **Producto agotado:** la máquina muestra "Agotado" y espera otra selección.
- **Cancelar o tiempo agotado:** la máquina devuelve el dinero introducido.
- **Último producto:** la máquina pasa a *Agotada*.

## Diagrama de casos de uso

[Casos de uso](https://github.com/Alejandracuesta/26-27-idsw1-AC/blob/entrega-003/entregas/cuestaAlejandra/images/casosDeUso.svg)

## Diagrama de contexto

Muestra en qué estado de la máquina se puede ejecutar el caso de uso:

- **Disponible:** se puede comprar.
- **Agotada:** ya no se puede comprar.

[Contexto](https://github.com/Alejandracuesta/26-27-idsw1-AC/blob/entrega-003/entregas/cuestaAlejandra/images/diagramaContexto.svg)

## Diagrama de estados — comprar Producto ()

Muestra el caso de uso paso a paso: *Esperando Selección* → *Esperando Pago* → *Dispensando Producto* → *Devolviendo Cambio* (si sobra dinero). Si se cancela, va a *Devolviendo Dinero*.

[Estados](https://github.com/Alejandracuesta/26-27-idsw1-AC/blob/entrega-003/entregas/cuestaAlejandra/images/diagramaEstados.svg)

## Definiciones

- **Crédito:** dinero que ha metido el actor.
- **Cambio:** diferencia entre el crédito y el precio, que la máquina devuelve.
- **Transición:** se escribe `evento [guarda] () / acción`.
