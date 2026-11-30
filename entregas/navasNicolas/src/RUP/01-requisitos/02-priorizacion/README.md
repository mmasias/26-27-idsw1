<div align=right>

<sub>[Al inicio](../../../README.md) / [RUP](../../README.md) / [Actores y casos de uso](../01-actores-casos-uso/README.md) / **Priorización** / [Detalle](../03-detalle-casos-uso/README.md)</sub>

</div>

# Priorización de casos de uso

Ordenación multicriterio según la actividad [Priorizar casos de uso](../../../../temario/contenidos/00007-CdU.PCdU.md): *"Resumen: primero, los de más riesgo"*.

<div align=center>

|Prioridad|Iteración|Caso de uso|Actor|Riesgo|Arquitectura|Dependencias|Valor|Justificación|
|-|-|-|-|-|-|-|-|-|
|**Crítica (1)**|Iteración 1|[`seleccionarProducto()`](../03-detalle-casos-uso/seleccionarProducto/README.md)|`Comprador`|Medio|Alto|Base para compra|Muy alto|Abre la sesión de compra, valida código/stock y habilita el pago.|
|**Crítica (1)**|Iteración 1|[`dispensarProducto()`](../03-detalle-casos-uso/dispensarProducto/README.md)|`Comprador`|Muy alto|Muy alto|Requiere pago cubierto|Muy alto|Mayor riesgo transaccional: garantiza atomicidad entre entrega física, stock y cobro.|
|**Crítica (1)**|Iteración 1|[`pagarEnEfectivo()`](../03-detalle-casos-uso/pagarEnEfectivo/README.md)|`Comprador`|Alto|Alto|Requiere producto seleccionado|Muy alto|Gestiona validación de efectivo, acumulación de saldo y disponibilidad de cambio.|
|**Crítica (1)**|Iteración 1|[`devolverCambio()`](../03-detalle-casos-uso/devolverCambio/README.md)|`Comprador`|Alto|Medio|Extiende a `dispensarProducto()`|Alto|Evita pérdidas de importe cuando el saldo en efectivo supera el precio.|
|**Alta (2)**|Iteración 2|[`pagarConTarjeta()`](../03-detalle-casos-uso/pagarConTarjeta/README.md)|`Comprador`|Alto|Alto|Requiere producto seleccionado|Muy alto|Incorpora autorización electrónica, rechazos y manejo de indisponibilidad.|
|**Alta (2)**|Iteración 2|[`cancelarCompra()`](../03-detalle-casos-uso/cancelarCompra/README.md)|`Comprador`|Medio|Medio|Requiere `COMPRA_PENDIENTE`|Alto|Permite abortar sin cargo y devolver íntegro el saldo en efectivo.|
|**Alta (2)**|Iteración 2|[`consultarCatalogo()`](../03-detalle-casos-uso/consultarCatalogo/README.md)|`Comprador`|Bajo|Medio|Ninguna|Alto|Expone códigos, precios y disponibilidad actualizada.|
|**Alta (2)**|Iteración 2|`iniciarSesion()` / `cerrarSesion()`|`PersonalNoAutenticado` / `Operador` / `Tecnico`|Medio|Alto|Base de acceso|Alto|Controla el acceso al panel de reposición y mantenimiento.|
|**Alta (2)**|Iteración 2|`reponerStock()`|`Operador`|Bajo|Medio|Requiere sesión de `Operador`|Muy alto|Mantiene operativo el inventario de la máquina.|
|**Media (3)**|Iteración 3|`cambiarModoServicio()`|`Tecnico`|Medio|Alto|Requiere sesión de `Tecnico`|Alto|Gestiona transiciones seguras entre servicio y mantenimiento.|
|**Media (3)**|Iteración 3|`gestionarEfectivo()`|`Operador`|Medio|Medio|Requiere sesión de `Operador`|Alto|Controla recaudación y reposición del fondo de cambio.|
|**Media (3)**|Iteración 3|`gestionarCatalogo()`|`Operador`|Bajo|Medio|Requiere sesión de `Operador`|Medio|Permite asignar productos y actualizar precios.|
|**Baja (4)**|Iteración 4|`diagnosticarSistema()`|`Tecnico`|Medio|Bajo|Requiere sesión de `Tecnico`|Medio|Facilita diagnóstico preventivo de averías.|
|**Baja (4)**|Iteración 4|`resolverIncidencia()`|`Tecnico`|Bajo|Bajo|Requiere sesión de `Tecnico`|Medio|Permite desbloquear compartimentos y cerrar incidencias.|
|**Baja (4)**|Iteración 4|`consultarRegistros()`|`Operador`|Bajo|Bajo|Requiere sesión de `Operador`|Medio|Resumen de ventas y estado para planificación de reposición.|

</div>
