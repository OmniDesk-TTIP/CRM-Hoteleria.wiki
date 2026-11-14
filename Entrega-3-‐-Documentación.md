# 📌 Resumen ejecutivo

En la tercer entrega el objetivo fue llevar a OmniDesk de una herramienta de atención y gestión de reservas a una **plataforma comercial y de servicios completa para el hotel**. El foco estuvo en cuatro ejes:

- **Cuidar el ciclo de la reserva:** las reservas pendientes ahora vencen automáticamente y Chamber intenta recuperarlas antes y después del vencimiento (US-22). Además, el huésped recibe un recordatorio previo al check-in y un mensaje de bienvenida el día de su llegada (US-23).
- **Generar más ventas:** el administrador puede crear y administrar promociones que Chamber aplica al cotizar (US-21), y segmentar con más precisión las campañas masivas según el estado de la estadía del huésped (US-13).
- **Ofrecer servicios dentro del hotel:** el huésped alojado puede pedir room service por chat y pagarlo con un link (US-24), y recibir por Telegram cartas en PDF del restó, el room service y el spa (US-25).
- **Mantener el contenido sin depender de un cambio técnico:** las galerías de fotos del spa y del restó se administran desde el panel y se reflejan en la landing (US-19).

# ⚖️ Qué decisiones tuvimos que tomar

* **Las promociones no se acumulan:** cuando a una misma reserva le corresponden varias promociones, se aplica solo la de mayor beneficio para el huésped. Evita descuentos impredecibles y simplifica el cálculo del precio final y de los indicadores de ingresos. Además, si una reserva con promoción se cancela, la devolución se calcula sobre el monto efectivamente abonado, según la política de cancelación vigente.
* **Vencimiento automático con plazo configurable:** para no bloquear habitaciones que nadie va a ocupar, toda reserva pendiente tiene una fecha de vencimiento, calculada con un plazo que el administrador configura desde el panel.
* **Recuperar antes de perder la reserva:** en lugar de solo dejar vencer las reservas, Chamber envía un recordatorio una única vez antes del vencimiento y, si la reserva vence, ofrece retomarla con los mismos datos o proponer alternativas si ya no hay disponibilidad.
* **Mensajes automáticos solo para reservas confirmadas y sin efectos secundarios:** los recordatorios y la bienvenida se envían una sola vez por reserva, no se envían para reservas pendientes, vencidas o canceladas, y si un envío falla (por ejemplo, el huésped bloqueó al bot) se registra sin afectar al resto de los envíos ni al estado de la reserva.
* **Room service restringido a huéspedes alojados y con confirmación obligatoria:** Chamber solo lo ofrece a quienes están actualmente alojados, valida que los ítems existan y estén disponibles, y no registra ningún pedido sin que el huésped confirme el resumen.
* **PDF generado automáticamente desde el panel:** las cartas se arman en el momento con la información cargada en el panel (solo ítems habilitados) en lugar de mantener archivos fijos.
* **Landing alimentada por la API:** se reemplazaron las imágenes fijas por galerías que la landing obtiene de la API, respetando el orden definido en el panel.

# 🚀 Qué se agregó/modificó en esta iteración
### Para la entrega N°3 se implementaron las siguientes funcionalidades:

## US-19: Galerías de fotos de spa y restó administrables desde el panel
### Descripción:
**Como** admin del hotel, **quiero** cargar, ordenar y eliminar desde el panel las fotos del spa y del restó, **para** que las galerías de la landing muestren fotos reales y actualizadas sin depender de un cambio técnico.

### Criterios de Aceptación:
* CA1: El panel tiene una sección de fotos para el spa y otra para el restó, donde el administrador puede subir imágenes mediante una zona de drag & drop (o selector de archivos). Se rechazan con un mensaje claro los formatos no soportados (por ejemplo, solo JPG, PNG y WEBP) y los archivos que superan el tamaño máximo.
* CA2: Se pueden subir varias fotos a la vez. Mientras se suben, la interfaz muestra un indicador de progreso y avisa cuando cada foto quedó guardada, o si hubo un error.
* CA3: El panel muestra las fotos cargadas de cada sección (miniatura, nombre y fecha de carga) y permite definir el orden en que aparecen en la galería.
* CA4: El administrador puede eliminar una foto, previa confirmación en pantalla. Al hacerlo se borra el archivo y deja de mostrarse en la landing.
* CA5: La landing obtiene las fotos del spa y del restó desde la API, en lugar de usar imágenes fijas, y las muestra en la galería de cada sección respetando el orden definido en el panel.
* CA6: Una foto cargada, reordenada o eliminada se refleja en la landing sin necesidad de un nuevo despliegue. Si una sección todavía no tiene fotos, la landing no muestra una galería vacía ni imágenes rotas.
* CA7: Solo usuarios autenticados con rol Administrador pueden subir, ordenar o eliminar fotos. La landing expone únicamente las fotos publicadas y ningún dato del panel.

## US-13: Filtro adicional de destinatarios en campañas masivas (Agregado)
### Descripción:
**Como** administrador del hotel, **quiero** segmentar los destinatarios de una campaña por el estado y huéspedes de su estadía, **para** enviar cada promoción o aviso solo a quienes me interesa y evitar mensajes irrelevantes.

### Criterios de Aceptación:
* CA1: Además de las opciones ya existentes (todos los contactos, huéspedes con reserva confirmada o contactos sin reserva), el administrador puede filtrar por estado de la estadía: alojados actualmente, con check-in próximo o con estadía finalizada.
* CA2: Para "check-in próximo" y "estadía finalizada" puede acotar por rango de fechas (por ejemplo, check-in entre dos fechas elegidas).
* CA3: El filtro nuevo se puede combinar con la selección de destinatarios existente.
* CA4: La vista previa muestra la cantidad de destinatarios que resulta de aplicar los filtros y pide confirmación antes de enviar. Si ningún contacto cumple los filtros, el panel lo avisa y no permite enviar.
* CA5: La campaña queda registrada en el historial con los filtros aplicados, además de la fecha y la cantidad de mensajes enviados y fallidos (US-13 CA5).
* CA6: Se mantiene el envío por lotes sin bloquear el panel ni el funcionamiento normal del bot (US-13 CA4), y el acceso exclusivo para usuarios autenticados con rol Administrador (US-13 CA6).

## US-21: Promociones del hotel
### Descripción:
**Como** administrador del hotel, **quiero** crear y administrar promociones desde el panel, **para** que Chamber y la landing las ofrezcan a los huéspedes y se fomenten nuevas reservas.

### Criterios de Aceptación:
* CA1: El admin puede crear y editar promociones desde el panel con título, descripción, beneficio (porcentaje de descuento), período de vigencia (fecha de inicio y de fin), a qué aplica (habitaciones o servicios del hotel) y condiciones opcionales, como una cantidad mínima de noches.
* CA2: Puede habilitar, deshabilitar y eliminar una promoción, previa confirmación en pantalla. Una promoción deshabilitada, eliminada o fuera de su vigencia deja de ofrecerse automáticamente.
* CA3: El panel muestra el listado de promociones con su estado (programada, vigente, vencida o deshabilitada) y permite filtrar por estado.
* CA4: Chamber informa las promociones vigentes cuando el huésped las consulta, y cuando cotiza una reserva que cumple las condiciones de una promoción le muestra el precio con el descuento aplicado y las condiciones.
* CA5: Al confirmar la reserva queda registrada la promoción aplicada y el precio final. Las promociones no se acumulan: si corresponden varias a la misma reserva, se aplica la de mayor beneficio para el huésped. El descuento otorgado alimenta los indicadores de ingresos.
* CA6: Si una reserva con promoción se cancela, la devolución se calcula sobre el monto efectivamente abonado, según la política de cancelación vigente.
* CA7: Solo usuarios autenticados con rol Administrador pueden crear, editar y eliminar promociones.

## US-22: Vencimiento y recupero de reservas pendientes
### Descripción:
Como administrador del hotel, quiero que las reservas pendientes de pago venzan automáticamente y que Chamber intente recuperarlas antes y después del vencimiento, para no bloquear habitaciones que nadie va a ocupar y convertir más reservas pendientes en confirmadas.

### Criterios de Aceptación:
* CA1: Toda reserva en estado "Pendiente" tiene una fecha y hora de vencimiento, calculada a partir de un plazo que el admin puede configurar desde el panel.
* CA2: Si llega el vencimiento sin que se haya abonado la seña, la reserva pasa automáticamente a "Vencida" y la habitación se libera de inmediato para otros huéspedes, sin intervención manual.
* CA3: Antes de que venza, Chamber le envía al huésped un recordatorio por Telegram con el tiempo restante y cómo completar el pago. El recordatorio se envía una sola vez por reserva.
* CA4: Cuando una reserva vence, Chamber avisa al huésped y le ofrece retomarla: si la habitación y las fechas siguen disponibles, genera una nueva reserva pendiente con los mismos datos; si no, le ofrece alternativas.
* CA5: Si el huésped paga la seña antes del vencimiento, la reserva pasa a "Confirmada", se cancelan los avisos pendientes y deja de poder vencer. Las reservas confirmadas nunca vencen automáticamente.
* CA6: El panel muestra las reservas vencidas (huésped, fechas y fecha de vencimiento) y permite filtrar por estado.
* CA7: Una reserva vencida no genera devolución, porque no hay seña abonada. Se conserva su registro con el motivo "Vencida por falta de pago".

## US-23: Pre-check-in y mensajes automáticos
### Descripción:
**Como** huésped con reserva confirmada, **quiero** recibir por Chamber un recordatorio antes de mi llegada y poder completar mi pre-check-in por chat, **para** llegar al hotel con todo resuelto y agilizar mi ingreso.

### Criterios de Aceptación:
* CA1: Chamber envía automáticamente por Telegram un recordatorio a los huéspedes con reserva confirmada antes del check-in (24hs antes), con la fecha, el horario de ingreso y la información útil para llegar. Se envía una sola vez por reserva.
* CA2: El día del check-in Chamber envía un mensaje de bienvenida con información útil para el ingreso (por ejemplo, horario de recepción y servicios disponibles) y, cuando corresponda, ofrece el spa y el restó).
* CA3: Los mensajes automáticos se envían solo para reservas confirmadas. No se envían para reservas pendientes, vencidas o canceladas, y se detienen si la reserva se cancela antes del envío.
* CA4: Si un envío del mensaje falla (por ejemplo, el huésped bloqueó al bot), queda registrado sin afectar al resto de los envíos ni al funcionamiento normal del bot ni afecta el estado de la reserva.

## US-24: Pedidos de room service por chat
### Descripción:
**Como** huésped alojado, **quiero** pedir room service desde el chat con Chamber, **para** recibir comida y bebida en mi habitación sin tener que llamar a recepción.

### Criterios de Aceptación:
* CA1: Chamber ofrece el room service sólo a huéspedes actualmente alojados, a pedido o de forma proactiva. No lo ofrece a huéspedes sin reserva, con reserva futura o con estadía finalizada.
* CA2: El huésped puede consultar el menú de room service por conversación o desde el link de la landing, y Chamber responde con la información cargada en el panel. Los ítems deshabilitados no se ofrecen.
* CA3: El huésped arma su pedido por chat indicando ítems y cantidades, y puede agregar aclaraciones (por ejemplo, sin sal). Chamber valida que los ítems existan y estén disponibles.
* CA4: Antes de enviar el pedido, Chamber muestra un resumen (ítems, cantidades, aclaraciones, total y número de habitación tomado de la reserva) y pide confirmación al huésped. No se registra ningún pedido sin esa confirmación.
* CA5: Fuera del horario del servicio, Chamber informa los horarios de room service y no toma el pedido.
* CA6: El pedido confirmado queda registrado y visible en el panel (huésped, habitación, ítems, total, fecha y hora), con un estado: "Recibido", "En preparación", "Entregado" o "Cancelado".
* CA7: El administrador puede cambiar el estado del pedido desde el panel. Cada vez que cambia, el huésped recibe un aviso por Chamber.
* CA8: El huésped puede cancelar su pedido por chat mientras esté en estado "Recibido", previa confirmación. Si ya está en preparación, Chamber le informa que no se puede cancelar.
* CA9: El total de cada pedido queda asociado a la reserva del huésped, se genera un link de pago (como el de las reservas) para que el huesped abone el servicio sin moverse de su habitación.
* CA10: Solo usuarios autenticados con rol Administrador pueden ver y gestionar los pedidos desde el panel.

## US-25: Cartas en PDF de restó, room service y spa
### Descripción:
**Como** huésped, **quiero** recibir por Chamber una carta en PDF prolija del restó, del room service y de los servicios del spa, para consultarla con comodidad, guardarla en mi celular y decidir qué pedir o reservar.

### Criterios de Aceptación:
* CA1: Cuando el huésped pide la carta del restó, la carta de room service o los servicios del spa, Chamber le envía por Telegram el PDF correspondiente, además de responder por conversación y de compartir el link de la landing.
* CA2: El PDF se genera automáticamente con la información cargada en el panel (nombre, descripción y precio de cada ítem y, en el caso del spa, la duración) e incluye únicamente los ítems y servicios habilitados.
* CA3: Los cambios hechos en el panel (ítems, precios, disponibilidad) se reflejan en el siguiente PDF que se envía, sin necesidad de un nuevo despliegue.
* CA4: El diseño es cuidado y coherente con la identidad del hotel (logo, colores y tipografía), organiza el contenido por categorías (por ejemplo, entradas, platos principales, postres y bebidas, o tipos de tratamiento) y se lee bien en la pantalla de un celular y de una computadora.
* CA5: Cada PDF indica el nombre del hotel y la fecha de actualización y, en el restó y el room service, los horarios del servicio.
* CA6: Chamber envía los PDF con el mismo criterio de huéspedes con reserva confirmada o alojados, y el de room service solo a huéspedes alojados.
* CA7: Si el restó, el room service o el spa no tienen ítems habilitados, Chamber lo informa en lugar de enviar un PDF vacío.
* CA8: El administrador puede previsualizar y descargar los PDF desde el panel. Solo usuarios autenticados con rol Administrador pueden acceder a esa función.

