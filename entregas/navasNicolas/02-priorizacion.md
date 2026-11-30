# Priorización de casos de uso

Ordenación multicriterio de los 14 casos de uso priorizando en primer lugar los de mayor riesgo técnico y contribución arquitectónica.

| Prioridad | Iteración | Caso de uso | Actor | Riesgo | Arquitectura | Dependencias | Valor | Justificación |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Crítica (1)** | Iteración 1 | `seleccionarProducto()` | `Comprador` | Medio | Alto | Base para compra | Muy alto | Valida código, stock y saldo acumulado; pasa a dispensación si el saldo alcanza o solicita la cuota restante. |
| **Crítica (1)** | Iteración 1 | `dispensarProducto()` | `Comprador` | Muy alto | Muy alto | Requiere pago cubierto | Muy alto | Mayor riesgo transaccional: garantiza atomicidad entre entrega física, stock y cobro. |
| **Crítica (1)** | Iteración 1 | `pagarConMonedas()` | `Comprador` | Alto | Alto | Ninguna (antes o tras seleccionar) | Muy alto | Gestiona validación de monedas, acumulación incremental de saldo y disponibilidad de cambio. |
| **Crítica (1)** | Iteración 1 | `devolverCambio()` | `Comprador` | Alto | Medio | Requiere `CAMBIO_PENDIENTE` tras `dispensarProducto()` | Alto | Evita pérdidas de importe devolviendo en monedas la diferencia cuando el saldo supera el precio. |
| **Alta (2)** | Iteración 2 | `pagarConMetodoElectronico()` | `Comprador` | Alto | Alto | Requiere producto seleccionado | Muy alto | Incorpora autorización de pagos electrónicos, rechazos y manejo de indisponibilidad. |
| **Alta (2)** | Iteración 2 | `cancelarCompra()` | `Comprador` | Medio | Medio | Requiere `COMPRA_PENDIENTE` o saldo en `REPOSO` | Alto | Permite abortar sin cargo y devolver íntegro el saldo en monedas acumulado. |
| **Alta (2)** | Iteración 2 | `consultarCatalogo()` | `Comprador` | Bajo | Medio | Ninguna | Alto | Expone códigos, precios y disponibilidad actualizada. |
| **Alta (2)** | Iteración 2 | `cambiarModoServicio()` | `Tecnico` | Medio | Alto | Ninguna | Alto | Gestiona transiciones seguras entre `EN_SERVICIO` y `EN_MANTENIMIENTO`. |
| **Alta (2)** | Iteración 2 | `reponerStock()` | `Tecnico` | Bajo | Medio | Requiere `EN_MANTENIMIENTO` | Muy alto | Mantiene operativo el inventario de la máquina. |
| **Media (3)** | Iteración 3 | `gestionarMonedas()` | `Tecnico` | Medio | Medio | Requiere `EN_MANTENIMIENTO` | Alto | Controla recaudación de monedas y reposición del fondo de cambio. |
| **Media (3)** | Iteración 3 | `gestionarCatalogo()` | `Tecnico` | Bajo | Medio | Requiere `EN_MANTENIMIENTO` | Medio | Permite asignar productos y actualizar precios. |
| **Baja (4)** | Iteración 4 | `diagnosticarSistema()` | `Tecnico` | Medio | Bajo | Requiere `EN_MANTENIMIENTO` | Medio | Facilita diagnóstico preventivo de averías. |
| **Baja (4)** | Iteración 4 | `resolverIncidencia()` | `Tecnico` | Bajo | Bajo | Requiere `EN_MANTENIMIENTO` | Medio | Permite desbloquear compartimentos y cerrar incidencias. |
| **Baja (4)** | Iteración 4 | `consultarRegistros()` | `Tecnico` | Bajo | Bajo | Requiere `EN_MANTENIMIENTO` | Medio | Resumen de ventas y estado para planificación de reposición. |
