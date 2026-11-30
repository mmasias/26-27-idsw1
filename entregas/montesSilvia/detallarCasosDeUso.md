##Casos de uso – Máquinas expendedoras de la planta -2
1. Objetivo y alcance
El sistema permite a los consumidores adquirir productos de las máquinas expendedoras de la planta -2 de la universidad, así como realizar las operaciones necesarias para su abastecimiento, administración y mantenimiento.

El modelo es una propuesta de análisis: los medios de pago, los mecanismos de devolución, los registros electrónicos y los canales de incidencias deberán comprobarse en las máquinas reales. Las operaciones que requieran servicios externos solo se consideran parte del sistema si existe una integración con ellos.
2. Actores
Actor	Responsabilidad
Consumidor	Adquirir productos. Incluye estudiantes, profesores, trabajadores y visitantes.
Reponedor	Consultar existencias, reponer y retirar productos.
Administrador	Gestionar precios, ventas y recaudación.
Técnico de mantenimiento	Diagnosticar y reparar averías.
Sistema de pago	Autorizar o rechazar operaciones electrónicas.


3. Catálogo de casos de uso
ID	Caso de uso	Actor principal
CU01	Consultar productos disponibles	Consumidor
CU02	Consultar precio de un producto	Consumidor
CU03	Comprar producto	Consumidor
CU04	Pagar en efectivo	Consumidor
CU05	Pagar con tarjeta	Consumidor
CU06	Cancelar compra	Consumidor
CU07	Recuperar dinero	Consumidor
CU08	Comunicar incidencia	Consumidor
CU09	Reponer productos	Reponedor
CU10	Consultar inventario	Reponedor
CU11	Retirar productos caducados	Reponedor
CU12	Modificar precios	Administrador
CU13	Consultar ventas	Administrador
CU14	Retirar dinero recaudado	Administrador
CU15	Diagnosticar averías	Técnico de mantenimiento
CU16	Reparar máquina	Técnico de mantenimiento


4. Especificación detallada
CU01 – Consultar productos disponibles
- Actor: Consumidor.
- Objetivo: Conocer qué productos se pueden adquirir.
- Precondiciones: La oferta de productos es accesible.
- Disparador: El consumidor consulta la oferta.
Flujo principal:
1. El consumidor consulta los productos expuestos o mostrados por la máquina.
2. La máquina indica la disponibilidad cuando dispone de esta función.
3. El consumidor identifica el producto que desea adquirir.
Flujos alternativos y excepciones:
- Si un producto está agotado, el consumidor puede elegir otro.
- Si la máquina está fuera de servicio, no puede iniciar una compra.
Postcondiciones: El consumidor conoce la oferta disponible. No se modifica el inventario.
CU02 – Consultar precio de un producto
- Actor: Consumidor.
- Objetivo: Conocer el importe de un producto antes de comprarlo.
- Precondiciones: El producto tiene un precio asignado.
- Disparador: El consumidor desea conocer un precio.
Flujo principal:
1. El consumidor identifica el producto.
2. Consulta su precio en la etiqueta o pantalla.
3. Comprueba el importe que debe pagar.
Flujos alternativos y excepciones:
- Si el precio no está disponible o no es legible, el consumidor puede desistir o comunicar una incidencia.
Postcondiciones: El consumidor conoce el precio o decide no continuar.
CU03 – Comprar producto
- Actor: Consumidor (secundario: Sistema de pago, si procede).
- Objetivo: Adquirir un producto y abonar su precio.
- Precondiciones: La máquina está operativa y existe al menos un producto disponible.
- Disparador: El consumidor inicia una compra.
Flujo principal:
1. El consumidor selecciona el producto.
2. La máquina comprueba su disponibilidad y muestra o confirma el precio.
3. El consumidor elige un medio de pago admitido.
4. Se procesa el pago mediante CU04 o CU05.
5. Una vez aceptado el pago, la máquina dispensa el producto.
6. La máquina devuelve el cambio si procede.
7. El consumidor recoge el producto.
8. La máquina registra la venta, actualiza las existencias si dispone de inventario electrónico y vuelve a estar disponible.
Flujos alternativos y excepciones:
- 2a. Producto agotado: se informa al consumidor y se permite otra selección.
- 4a. Pago insuficiente: se solicita el importe restante.
- 4b. Pago rechazado: se permite reintentar o cancelar.
- Antes de la dispensación, cuando la operación lo permita, el consumidor puede cancelar (CU06).
- 5a. Fallo de dispensación: se intenta anular el cargo o devolver el importe (CU07); si falla, se comunica una incidencia.
- 6a. Fallo de devolución del cambio: se informa del importe pendiente y se comunica una incidencia, sin tratarlo como una falta de entrega.
Postcondiciones: Éxito: producto dispensado, pago completado y venta registrada si existe registro. Fallo: no se registra una venta exitosa sin entrega; cualquier importe pendiente queda identificado para su resolución.
CU04 – Pagar en efectivo
- Actor: Consumidor.
- Objetivo: Abonar el precio mediante efectivo admitido.
- Precondiciones: Existe una compra en curso y la máquina admite efectivo.
- Disparador: El consumidor introduce dinero.
Flujo principal:
1. La máquina identifica y valida el efectivo introducido.
2. Acumula el saldo válido.
3. Comprueba que el saldo cubre el precio y que puede gestionar el cambio necesario.
4. Confirma el pago y conserva el saldo sobrante para su devolución.
Flujos alternativos y excepciones:
- Efectivo no admitido: se rechaza.
- Saldo insuficiente: se espera más dinero.
- Cambio no disponible: se informa y se ofrece importe exacto u otro medio de pago, o cancelación.
Postcondiciones: El pago queda aceptado o la compra continúa pendiente; el cambio se devuelve según el flujo de compra.
CU05 – Pagar con tarjeta
- Actor: Consumidor (secundario: Sistema de pago).
- Objetivo: Abonar el precio por vía electrónica.
- Precondiciones: Existe una compra en curso y el terminal admite tarjeta.
- Disparador: El consumidor presenta la tarjeta.
Flujo principal:
1. La máquina solicita el importe al terminal.
2. El consumidor presenta la tarjeta o dispositivo compatible.
3. El sistema de pago procesa la autorización.
4. La máquina recibe la confirmación y continúa la compra.
Flujos alternativos y excepciones:
- Pago rechazado: se permite reintentar o cancelar.
- Error de conexión o respuesta incierta: se evita repetir el cargo hasta conocer su estado y se informa de la incidencia.
Postcondiciones: Pago aceptado o no confirmado; no se dispensa el producto sin confirmación suficiente.
CU06 – Cancelar compra
- Actor: Consumidor.
- Objetivo: Interrumpir una compra que todavía es cancelable.
- Precondiciones: Existe una compra en curso y no se ha iniciado una entrega irreversible.
- Disparador: El consumidor solicita cancelar.
Flujo principal:
1. La máquina interrumpe la operación.
2. Comprueba si existe saldo o cargo pendiente.
3. Si corresponde, solicita la devolución o anulación mediante CU07.
4. Cierra la compra sin dispensar el producto.
Flujos alternativos y excepciones:
- Si no existe saldo, se cancela directamente.
- Si falla la devolución, se informa del importe pendiente y se comunica una incidencia.
Postcondiciones: Compra cancelada; importe devuelto, anulado o pendiente de resolución identificado.
CU07 – Recuperar dinero
- Actor: Consumidor.
- Objetivo: Obtener una devolución cuando corresponda.
- Precondiciones: Existe un saldo, cambio o cargo que debe devolverse.
- Disparador: Se produce una cancelación, fallo de entrega u otra situación con derecho a devolución.
Flujo principal:
1. La máquina determina el importe a devolver.
2. Devuelve efectivo o solicita la anulación o devolución electrónica según el medio de pago.
3. Informa del resultado.
Flujos alternativos y excepciones:
- Si la devolución no puede realizarse, se informa al consumidor y se comunica la incidencia por el canal disponible.
Postcondiciones: Importe devuelto o solicitud de devolución pendiente identificada.
CU08 – Comunicar incidencia
- Actor: Consumidor.
- Objetivo: Informar de una avería o problema de compra.
- Precondiciones: Existe un problema y un canal de comunicación accesible.
- Disparador: El consumidor detecta una incidencia.
Flujo principal:
1. Identifica la máquina y describe el problema.
2. Facilita los datos necesarios, como fecha, importe y producto, si procede.
3. Envía la comunicación por el canal habilitado.
Flujos alternativos y excepciones:
- Si no existe un canal integrado, utiliza el contacto indicado por el operador; esta interacción queda fuera del software de la máquina.
Postcondiciones: La incidencia se comunica al responsable, sin garantizar su resolución inmediata.
CU09 – Reponer productos
- Actor: Reponedor.
- Objetivo: Abastecer la máquina.
- Precondiciones: El reponedor tiene acceso autorizado y la máquina puede ponerse en modo de servicio.
- Disparador: Se detecta necesidad de reposición.
Flujo principal:
1. Se suspenden las compras durante la intervención.
2. El reponedor abre la máquina y carga los productos en sus posiciones.
3. Comprueba su colocación y actualiza las existencias si procede.
4. Cierra la máquina y verifica su disponibilidad.
Flujos alternativos y excepciones:
- Producto incompatible o falta de espacio: no se carga.
- Avería detectada: se comunica al técnico y se mantiene fuera de servicio si procede.
Postcondiciones: Productos repuestos y máquina disponible si supera la comprobación.
CU10 – Consultar inventario
- Actor: Reponedor.
- Objetivo: Conocer las existencias.
- Precondiciones: Acceso autorizado a la información o a la máquina.
- Disparador: El reponedor necesita planificar la reposición.
Flujo principal:
1. Consulta el registro de existencias o realiza un recuento físico.
2. Identifica productos agotados o con pocas unidades.
Flujos alternativos y excepciones:
- Si el registro no coincide con el recuento, se comunica o corrige la discrepancia según los permisos.
Postcondiciones: Existencias conocidas; no se modifica el stock por la consulta.
CU11 – Retirar productos caducados
- Actor: Reponedor.
- Objetivo: Impedir la venta de productos no aptos.
- Precondiciones: Acceso autorizado para revisar los productos.
- Disparador: Se realiza una revisión de fechas.
Flujo principal:
1. El reponedor revisa los productos.
2. Retira los caducados o no aptos.
3. Actualiza el inventario si procede.
4. Cierra la máquina y comprueba su funcionamiento.
Flujos alternativos y excepciones:
- Si no hay productos que retirar, termina la revisión sin cambios.
Postcondiciones: Los productos retirados ya no están disponibles para la venta.
CU12 – Modificar precios
- Actor: Administrador.
- Objetivo: Actualizar el precio de venta.
- Precondiciones: Acceso autorizado y producto identificado.
- Disparador: El administrador decide cambiar un precio.
Flujo principal:
1. Selecciona el producto.
2. Introduce o configura el nuevo precio.
3. Valida y guarda el cambio.
4. Comprueba que el precio mostrado coincide con el aplicado.
Flujos alternativos y excepciones:
- Precio inválido o error al guardar: se conserva el precio anterior y se informa del problema.
Postcondiciones: Nuevo precio aplicado a las compras posteriores, si la modificación se confirma.
CU13 – Consultar ventas
- Actor: Administrador.
- Objetivo: Conocer las ventas e ingresos.
- Precondiciones: Acceso autorizado y existencia de registros consultables.
- Disparador: El administrador solicita información de ventas.
Flujo principal:
1. Selecciona la máquina y el periodo si el sistema lo permite.
2. Consulta las operaciones registradas.
3. Revisa los importes y unidades vendidas.
Flujos alternativos y excepciones:
- Si no hay ventas en el periodo, se muestra un resultado vacío.
- Si no existe registro electrónico, se recurre a los registros externos disponibles.
Postcondiciones: Información consultada sin modificar las ventas.
CU14 – Retirar dinero recaudado
- Actor: Administrador.
- Objetivo: Recoger el efectivo de la máquina.
- Precondiciones: Acceso autorizado al compartimento de recaudación y máquina en modo de servicio.
- Disparador: Se programa o solicita una retirada.
Flujo principal:
1. El administrador accede al compartimento.
2. Retira y contabiliza el efectivo.
3. Registra la retirada si procede.
4. Cierra el compartimento y comprueba la disponibilidad de la máquina.
Flujos alternativos y excepciones:
- Si existe una discrepancia o problema de acceso, se comunica la incidencia.
Postcondiciones: Efectivo retirado y operación registrada cuando exista esa función.
CU15 – Diagnosticar averías
- Actor: Técnico de mantenimiento.
- Objetivo: Identificar el origen de un fallo.
- Precondiciones: Acceso autorizado y necesidad de revisión.
- Disparador: Se detecta o comunica una avería.
Flujo principal:
1. El técnico pone la máquina en modo de servicio.
2. Inspecciona los componentes y consulta los errores disponibles.
3. Realiza las comprobaciones necesarias.
4. Determina el fallo o las pruebas adicionales requeridas.
Flujos alternativos y excepciones:
- Si no logra identificar el fallo, mantiene la máquina fuera de servicio cuando exista riesgo de funcionamiento incorrecto.
Postcondiciones: Diagnóstico obtenido o revisión pendiente.
CU16 – Reparar máquina
- Actor: Técnico de mantenimiento.
- Objetivo: Restablecer el funcionamiento correcto.
- Precondiciones: Existe una avería identificada y acceso autorizado.
- Disparador: El técnico inicia la reparación.
Flujo principal:
1. Mantiene la máquina fuera de servicio durante la intervención.
2. Repara o sustituye los componentes afectados.
3. Realiza pruebas de funcionamiento.
4. Si las pruebas son satisfactorias, devuelve la máquina al servicio.
Flujos alternativos y excepciones:
- Si faltan repuestos o las pruebas fallan, la máquina permanece fuera de servicio y la reparación queda pendiente.
Postcondiciones: Máquina operativa si se confirma la reparación; en otro caso, permanece fuera de servicio.
5. Relaciones entre casos de uso
- CU04 y CU05 son especializaciones de la operación abstracta «Procesar pago», incluida obligatoriamente en CU03. Se ejecuta el medio elegido, no ambos.
- CU06 extiende CU03 cuando el consumidor solicita cancelar y la compra aún es cancelable.
- CU07 extiende CU06 cuando existe un importe que devolver, y puede extender CU03 ante un fallo de entrega o devolución pendiente.
- CU08 puede iniciarse de forma independiente cuando el consumidor detecta un problema.
- Seleccionar, comprobar disponibilidad y dispensar producto se describen como pasos internos de CU03, sin convertirlos necesariamente en casos de uso independientes.
6. Reglas generales
- No se permite adquirir un producto agotado ni dispensarlo sin confirmación del pago.
- Las operaciones de gestión y mantenimiento requieren autorización.
- No se permite comprar durante una intervención que impida el funcionamiento normal.
- Si un pago o devolución queda en estado incierto, debe evitarse el cobro duplicado y facilitarse su resolución.
7. Conclusión
La especificación recoge las interacciones principales entre los actores y las máquinas expendedoras. El caso de uso Comprar producto es el núcleo del sistema y contempla tanto una compra satisfactoria como las situaciones alternativas de cancelación, rechazo de pago y fallo de entrega. Los demás casos de uso permiten mantener la disponibilidad de las máquinas y gestionar su funcionamiento.