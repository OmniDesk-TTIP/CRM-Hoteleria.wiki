## Resumen Ejecutivo: Entrega 1
### Resumen ejecutivo
En esta entrega el hotel puede "enseñarle" cosas nuevas a Chamber sin tocar código (reglas base cargadas como documentos), que Chamber venda más servicios además de las habitaciones y que el hotel se comunique con sus huéspedes antes, durante y después de la estadía. Además pulimos como el bot ofrece fechas para las reservas y definimos las políticas de cancelación.

### Qué decisiones tuvimos que tomar:

### Qué se agregó/modificó en esta iteración:
Para la entrega N°2 se implementaron las siguientes funcionalidades:

## US-11: Administración de las reglas base del hotel (base de conocimiento)

### Descripción:
Como administrador del hotel, quiero cargar, visualizar y eliminar documentos (PDF, TXT) con las reglas y la información del hotel, para que Chamber responda a los huéspedes con información real y actualizada sin depender de un cambio técnico.

### Criterios de Aceptación:

* CA1 - Carga de archivos: El panel permite subir documentos PDF y TXT mediante una zona de drag & drop (o selector de archivos). Se rechazan con un mensaje claro los formatos no soportados.
* CA2 - Indicador de procesamiento: Mientras el backend procesa y vectoriza el contenido, la interfaz muestra un indicador de carga y avisa cuando el documento quedó indexado, o si hubo un error.
* CA3 - Listado de documentos: El panel muestra la lista de documentos actualmente indexados por el sistema de embeddings (nombre, tipo y fecha de carga).
* CA4 - Eliminación segura: El administrador puede eliminar un documento, previa confirmación en pantalla. Al hacerlo se borran el archivo y sus embeddings de la base de datos, para que el bot no responda con información obsoleta.
* CA5 - Reflejo en el bot: Una vez indexado (o eliminado) un documento, Chamber usa (o deja de usar) esa información en la siguiente consulta del huésped, sin reiniciar el servidor.
* CA6 - Seguridad: Solo usuarios autenticados con rol Administrador pueden acceder a esta sección.


## US-12: Mejora del ofrecimiento de fechas para evitar huecos de un día

### Descripción:
Como deuño del hotel, quiero que Chamber evite ofrecer o aceptar fechas que dejen una noche suelta e imposible de vender entre dos reservas, para maximizar la ocupación y reducir las noches perdidas.

### Criterios de Aceptación:
* CA1 - Al cotizar o sugerir fechas, se detecta si la reserva dejaría una única noche libre entre esa reserva y otra existente (antes o después) en la misma habitación.
* CA2 - Entre las alternativas disponibles, el bot prioriza las que no generan huecos de un día y no las ofrece si existe una opción equivalente sin hueco.
* CA3 - Si la fecha pedida genera un hueco, Chamber propone con tono cordial una variante cercana (extender o correr un día) que lo evite, sin imponerla.
* CA4 - Si el huésped insiste en las fechas originales y la habitación está disponible, se permite la reserva.
* CA5 - El cambio mantiene las reglas de la US-7 (misma cantidad de noches, rango acotado de búsqueda) y no afecta la carga manual desde el panel.

## US-13: Campañas masivas por Telegram

### Descripción:
Como administrador del hotel, quiero enviar mensajes masivos (promociones, novedades, avisos) a los huéspedes que interactuaron con Chamber, para comunicar ofertas y fomentar nuevas reservas.

### Criterios de Aceptación:
* CA1 - El administrador puede redactar una campaña (título y mensaje, con imagen opcional) desde el panel de gestión.
* CA2 - Puede elegir los destinatarios (todos los contactos, huéspedes con reserva confirmada o contactos sin reserva).
* CA3 - Antes de enviar, en el panel se muestra una vista previa y la cantidad de destinatarios, y pide confirmación.
* CA4 - El envío respeta los límites de Telegram (envío por lotes) y no bloquea el panel ni el funcionamiento normal del bot.
* CA5 - Cada campaña queda registrada con fecha, cantidad de mensajes enviados y fallidos (por ejemplo usuarios que bloquearon al bot).
* CA6 - Solo usuarios autenticados con rol Administrador pueden crear y enviar campañas.


## US-14: Políticas de cancelación y gestión de devoluciones pendientes

### Descripción:
Como administrador del hotel, quiero definir las políticas de cancelación y gestionar las devoluciones que se generan al cancelar reservas pagadas, para aplicar reglas claras a los huéspedes y no perder el control de los reintegros pendientes.

### Criterios de Aceptación:
* CA1 - El administrador puede crear y editar políticas de cancelación (por ejemplo, porcentaje de devolución de la seña según los días de anticipación al check-in).
* CA2 - Al cancelar una reserva (desde el panel o a pedido del huésped), el sistema calcula el monto a devolver según la política vigente.
* CA3 - Chamber informa la política de cancelación durante la reserva y ante consultas, y comunica el monto a reintegrar cuando corresponda.
* CA4 - Las cancelaciones con reintegro generan una devolución en estado "Pendiente", visible en un listado del panel (reserva, huésped, monto, fecha de cancelación).
* CA5 - El administrador puede marcar la devolución como realizada, registrando la fecha. El listado permite filtrar por estado.
* CA6 - Las reservas canceladas conservan la política aplicada y el monto devuelto, y esta información alimenta los indicadores de ingresos.
* CA7 - Se mantiene la cancelación segura de la US-5 (doble confirmación y liberación inmediata de la habitación).

## US-15: Landing pública para huéspedes (galerías y menús)

### Descripción:
Como huésped, quiero acceder desde Chamber a una página web del hotel donde pueda ver las galerías de fotos y los menús del restaurante y del room service, para conocer la oferta con comodidad y decidir qué pedir o reservar.

### Criterios de Aceptación:
* CA1 - Chamber envía el link de la landing cuando el huésped pide ver fotos, menús o servicios, o cuando le ofrece un servicio. La página se abre sin registro ni login.
* CA2 - La landing muestra fotos de habitaciones, del spa, del restó, el menú del restaurante y el menú de room service, con navegación clara entre secciones.
* CA3 - Lo que se carga o modifica desde el panel (fotos, ítems, precios, disponibilidad) se refleja en la landing sin necesidad de un nuevo despliegue.
* CA4 - Las habitaciones, servicios o ítems deshabilitados no se muestran en la landing.
* CA5 - La página se visualiza correctamente en celulares, porque el acceso es desde Telegram.
* CA6 - La landing es solo informativa. No expone datos de reservas ni de huéspedes, ni permite acciones de administración.
* CA7 - El link puede abrir directamente la sección pedida (por ejemplo, el menú del restó o la galería del spa).

## US-16: Room service ofrecido por el bot

### Descripción
Como huésped alojado en el hotel, quiero pedir room service a través de Chamber, para recibir comidas o bebidas en mi habitación sin llamar a recepción.

### Criterios de Aceptación
* CA1 - El administrador carga y edita los ítems de room service (nombre, descripción, precio, disponibilidad) desde el panel, y el menú se publica en la landing.
* CA2 - Chamber ofrece el servicio solo a huéspedes con una reserva vigente (en curso) y deriva a la habitación asignada.
* CA3 - Chamber envía el link al menú de room service. El huésped arma su pedido por conversación y Chamber confirma el detalle y el total antes de registrarlo.
* CA4 - El pedido queda registrado y visible en el panel con habitación, detalle, horario y estado (Pendiente, En preparación, Entregado).
* CA5 - Chamber no ofrece ítems deshabilitados y lo comunica con un tono cordial si el huésped los pide.

## US-17: Ofrecimiento de servicios internos del hotel (Spa y Restaurante)
### Descripción:
Como huésped (con reserva confirmada o alojado), quiero que Chamber me ofrezca los servicios internos del hotel, para conocer la propuesta y reservar un turno o una mesa sin salir de la conversación.

### Criterios de Aceptación:
* CA1 - El administrador del hotel puede cargar y editar desde el panel los servicios de spa (nombre, descripción, duración, precio, disponibilidad) y la información del restaurante (menú, horarios, precios, disponibilidad). El menú del restó se publica en la landing.
* CA2 - Chamber ofrece el spa y el restaurante solo a huéspedes con reserva confirmada o actualmente alojados, ya sea a pedido o de forma proactiva.
* CA3 - El huésped puede consultar servicios, menú y precios por conversación, y Chamber responde con la información cargada en el panel.
* CA4 - Solicitud de turno (Spa): El huésped puede solicitar un servicio de spa; la solicitud queda registrada y visible en el panel.
* CA5 - Solicitud de mesa (Restó): El huésped puede pedir una mesa indicando fecha, horario y cantidad de personas; la solicitud queda registrada y visible en el panel.
* CA6 - El administrador puede subir, ordenar y eliminar las fotos del spa y del restó desde el panel. Las galerías se muestran en la landing y Chamber comparte el link cuando el huésped quiere ver el espacio.
* CA7 - Si un servicio o ítem se deshabilita, Chamber deja de ofrecerlo en la próxima consulta y deja de mostrarse en la landing.

## US-18: Encuesta de satisfacción post-estadía
### Descripción:
Como dueño del hotel, quiero enviar una encuesta de satisfacción a los huéspedes al finalizar su estadía para conocer su experiencia y mejorar el servicio.

### Criterios de Aceptación:
* CA1 - Una vez finalizada la estadía, se envía através de Chamber la invitación a completar la encuesta, solo una vez por reserva.
* CA2 - El huésped completa un formulario con una calificación general, calificaciones por aspecto (por ejemplo, limpieza, atención, servicios) y un comentario opcional.
* CA3 - El formulario no permite enviar sin las calificaciones obligatorias y no admite una segunda respuesta para la misma reserva.
* CA4 - Las respuestas quedan asociadas a la reserva y al huésped.
* CA5 - Visualización en el panel: El administrador ve las respuestas con filtros por período y el promedio de calificaciones por aspecto.
* CA6 - Solo usuarios autenticados con rol Administrador pueden ver los resultados.