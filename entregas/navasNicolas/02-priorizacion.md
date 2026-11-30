# Priorización de casos de uso

Ordenación multicriterio priorizando en primer lugar los casos de uso de mayor riesgo técnico y contribución arquitectónica.

| Prioridad | Iteración | Caso de uso | Actor | Riesgo | Arquitectura | Dependencias | Valor | Justificación |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Crítica (1)** | Iteración 1 | `seleccionarProducto()` | `Comprador` | Medio | Alto | Base para compra | Muy alto | Abre la sesión de compra, valida código/stock y habilita el pago. |
| **Crítica (1)** | Iteración 1 | `dispensarProducto()` | `Comprador` | Muy alto | Muy alto | Requiere pago cubierto | Muy alto | Mayor riesgo transaccional: garantiza atomicidad entre entrega física, stock y cobro. |
| **Crítica (1)** | Iteración 1 | `pagarConMonedas()` | `Comprador` | Alto | Alto | Requiere producto seleccionado | Muy alto | Gestiona validación de monedas, acumulación de saldo y disponibilidad de cambio. |
| **Crítica (1)** | Iteración 1 | `devolverCambio()` | `Comprador` | Alto | Medio | Requiere `CAMBIO_PENDIENTE` tras `dispensarProducto()` | Alto | Evita pérdidas de importe devolviendo en monedas la diferencia cuando el saldo supera el precio. |
| **Alta (2)** | Iteración 2 | `pagarConMetodoElectronico()` | `Comprador` | Alto | Alto | Requiere producto seleccionado | Muy alto | Incorpora autorización de pagos electrónicos, rechazos y manejo de indisponibilidad. |
| **Alta (2)** | Iteración 2 | `cancelarCompra()` | `Comprador` | Medio | Medio | Requiere `COMPRA_PENDIENTE` | Alto | Permite abortar sin cargo y devolver íntegro el saldo en monedas acumulado. |
| **Alta (2)** | Iteración 2 | `consultarCatalogo()` | `Comprador` | Bajo | Medio | Ninguna | Alto | Expone códigos, precios y disponibilidad actualizada. |
| **Alta (2)** | Iteración 2 | `iniciarSesion()` / `cerrarSesion()` | `PersonalNoAutenticado` / `Operador` / `Tecnico` | Medio | Alto | Base de acceso | Alto | Controla el acceso al panel de reposición y mantenimiento. |
| **Alta (2)** | Iteración 2 | `reponerStock()` | `Operador` | Bajo | Medio | Requiere sesión de `Operador` | Muy alto | Mantiene operativo el inventario de la máquina. |
| **Media (3)** | Iteración 3 | `cambiarModoServicio()` | `Tecnico` | Medio | Alto | Requiere sesión de `Tecnico` | Alto | Gestiona transiciones seguras entre servicio y mantenimiento. |
| **Media (3)** | Iteración 3 | `gestionarMonedas()` | `Operador` | Medio | Medio | Requiere sesión de `Operador` | Alto | Controla recaudación de monedas y reposición del fondo de cambio. |
| **Media (3)** | Iteración 3 | `gestionarCatalogo()` | `Operador` | Bajo | Medio | Requiere sesión de `Operador` | Medio | Permite asignar productos y actualizar precios. |
| **Baja (4)** | Iteración 4 | `diagnosticarSistema()` | `Tecnico` | Medio | Bajo | Requiere sesión de `Tecnico` | Medio | Facilita diagnóstico preventivo de averías. |
| **Baja (4)** | Iteración 4 | `resolverIncidencia()` | `Tecnico` | Bajo | Bajo | Requiere sesión de `Tecnico` | Medio | Permite desbloquear compartimentos y cerrar incidencias. |
| **Baja (4)** | Iteración 4 | `consultarRegistros()` | `Operador` | Bajo | Bajo | Requiere sesión de `Operador` | Medio | Resumen de ventas y estado para planificación de reposición. |
