# Resumen Ejecutivo: Entrega 1

## 📌 Resumen ejecutivo
En esta iteración, el objetivo principal fue evolucionar la Prueba de Concepto hacia un producto utilizable por el personal del hotel: pasamos de un flujo conversacional que funcionaba de punta a punta para el huésped a una **plataforma de gestión completa**. El foco estuvo puesto en tres ejes: que el hotel pueda **controlar su operación** (reservas e inventario de habitaciones), que pueda **intervenir cuando el bot no alcanza** (derivación a un operador humano) y que pueda **medir el impacto** de la automatización (dashboards operativos y de métricas), mejorando además la conversión del bot con la sugerencia proactiva de fechas alternativas.

## 🚀 Qué se agregó/modificó en esta iteración
Sobre las bases de la POC, se implementaron las siguientes funcionalidades:

*   **Gestión de Reservas (US-5):** Panel de administración con listado paginado y filtros por estado y fecha, y alta, edición y cancelación manual de reservas. Cada reserva registra su origen (Bot o Manual) y toda alta o modificación valida la disponibilidad en PostgreSQL para evitar solapamientos.
*   **Inventario de Habitaciones (US-6):** CRUD completo de habitaciones (número, tipo, capacidad, precio base y estado) con validación de duplicados y precios positivos. Los cambios impactan de inmediato en las cotizaciones del bot.
*   **Sugerencia de Fechas Alternativas (US-7):** Cuando no hay disponibilidad en la fecha pedida, el servicio busca bloques libres de la misma cantidad de noches cerca de la fecha original, y Chamber los ofrece con un tono empático en lugar de cortar la conversación.
*   **Intervención Manual / Handover (US-8):** Detección de pedidos de atención humana, silenciamiento del bot por sesión de chat, vista de chats en el panel para leer el historial y responder al huésped por Telegram, y control para devolver la conversación a Chamber.
*   **Panel de Control Operativo (US-9):** Pantalla "Home" que consolida alertas de atención inmediata (chats derivados, reservas pendientes, check-ins del día), el mapa de ocupación de los próximos 14 días, los próximos ingresos y los indicadores de ingresos del mes.
*   **Dashboard de Métricas del Bot (US-10):** Estadísticas de ventas por origen (Bot vs. Manual), tasa de derivación a humano e ingresos generados de forma automática vía Mercado Pago, con filtros temporales.

## ⚖️ Qué decisiones tuvieron que tomar

*   **Construcción del Front-End Administrativo:** Lo que quedó fuera de la POC pasó a ser el eje de esta entrega. Se priorizó el panel en React para que el hotel pueda operar sin depender de la base de datos ni de intervenciones técnicas.
*   **Baja Lógica (Soft Delete) en Reservas y Habitaciones:** En lugar de borrar registros, se decidió cancelar reservas y deshabilitar habitaciones mediante un cambio de estado. Esto preserva el historial y las reservas pasadas asociadas, y alimenta correctamente las métricas.
*   **Carga Manual sin Pasar por la IA:** El administrador puede registrar reservas telefónicas o presenciales sin Telegram ni pago por Mercado Pago. Para no perder visibilidad, se decidió guardar el **origen** de cada reserva, lo que habilita tanto la trazabilidad en la tabla como las métricas del bot.
*   **Handover por Estado de Sesión:** Para la intervención humana se optó por un estado en la sesión del chat (`BOT` / `HUMAN`). En modo humano los mensajes del huésped se guardan pero no se envían a Gemini, evitando que el bot y el operador se pisen y ahorrando consumo del modelo.
*   **Alternativas Acotadas:** Para no sobrecargar el prompt de Gemini ni abrumar al huésped, la búsqueda de fechas alternativas se limita a un rango de días alrededor de la fecha original y devuelve pocas opciones, siempre respetando la cantidad de noches solicitada.
*   **Dos Vistas con Propósitos Distintos:** Se separó el panel operativo del día a día (US-9: qué atender hoy) del dashboard de métricas (US-10: qué tan bien funciona el bot), para que cada rol vea la información relevante a su tarea sin mezclar operación y análisis.

---

# US-5: Gestión de reservas en el panel de administración

## 📖 Descripción
> **Como** administrador del hotel,
> **quiero** visualizar, crear manualmente, editar y eliminar/cancelar reservas desde el panel centralizado,
> **para** mantener el control total de la ocupación, gestionar reservas telefónicas o presenciales, y corregir eventualidades operativas.

---

## ✅ Criterios de Aceptación

- **CA1 - Visualización y Filtrado:** El panel debe cargar el listado histórico y activo de reservas, permitiendo filtrar correctamente por estado (Pendiente, Confirmada, Cancelada) y rango de fechas.
- **CA2 - Creación Manual (Bypass de IA):** El administrador debe poder registrar una reserva sin requerir interacción de Telegram ni pago de Mercado Pago, asignando el estado inicial manualmente.
- **CA3 - Prevención de Conflictos (Update/Create):** Al crear o editar las fechas/habitación de una reserva, el sistema debe consultar la disponibilidad en PostgreSQL; si la habitación ya está ocupada para esas fechas, debe bloquear la acción y mostrar un mensaje de error claro en el frontend.
- **CA4 - Trazabilidad (Origen):** El sistema debe poder diferenciar visualmente en la tabla qué reservas fueron generadas automáticamente por "Chamber" (Bot) y cuáles fueron cargadas de forma "Manual" por un administrador.
- **CA5 - Cancelación Segura:** Al eliminar o cancelar una reserva, la habitación debe quedar inmediatamente liberada y disponible para nuevas consultas de disponibilidad (tanto para el bot como para carga manual). El sistema debe pedir una doble confirmación en pantalla antes de ejecutar esta acción.

# US-6: Gestión del Inventario de Habitaciones (CRUD)

## 📖 Descripción
> **Como** administrador del hotel,
> **quiero** gestionar (crear, visualizar, editar y deshabilitar) las habitaciones del sistema,
> **para** mantener el inventario actualizado, controlar los precios base y asegurar que el asistente virtual ofrezca únicamente la disponibilidad real.

---

## ✅ Criterios de Aceptación

- **CA1 - Visualización Completa:** El panel debe mostrar todo el inventario de habitaciones con sus respectivos precios, capacidades y estados actuales.
- **CA2 - Prevención de Duplicados:** El sistema (tanto en front como en back) debe arrojar un error claro si se intenta crear una habitación con un número o identificador que ya existe.
- **CA3 - Baja Segura (Soft Delete):** Al "eliminar" una habitación, el sistema no debe borrar el registro físicamente de la base de datos (para no romper las reservas asociadas a ella en el pasado), sino que debe cambiar su estado a inactiva/deshabilitada.
- **CA4 - Reflejo en el Bot:** Si el administrador cambia el precio base de una habitación o la deshabilita en el panel, Chamber debe utilizar inmediatamente el nuevo valor o dejar de ofrecerla en la próxima cotización que solicite un huésped en Telegram, sin necesidad de reiniciar el servidor.

# US-7: Sugerencia proactiva de fechas alternativas por el bot

## 📖 Descripción
> **Como** huésped,
> **quiero** que el asistente me ofrezca fechas cercanas disponibles si mi solicitud original está ocupada,
> **para** poder ajustar mi viaje y concretar la estadía sin tener que adivinar o consultar múltiples veces.

---

## ✅ Criterios de Aceptación

- **CA1 - Gatillo de Sugerencias:** El sistema debe disparar la búsqueda de alternativas de fechas únicamente cuando la habitación solicitada (o cualquier habitación que cumpla con la cantidad de personas) no tenga disponibilidad en la fecha exacta requerida por el huésped.
- **CA2 - Coherencia del Bloque:** Las fechas sugeridas deben respetar estrictamente la cantidad de noches que el usuario quería originalmente. (Si pidió un fin de semana de 2 noches, no se le debe sugerir solo 1 noche suelta).
- **CA3 - Límite de Búsqueda:** La búsqueda de disponibilidad alternativa debe estar acotada a un rango razonable (ej. hasta 14 días antes o después de la fecha original) para mantener la eficiencia de la base de datos.
- **CA4 - Tono y Comunicación:** Chamber no debe responder con un mensaje seco de error. Debe formular una respuesta cordial, por ejemplo: *"Lamentablemente no tengo disponibilidad para el 15 de Octubre, pero si tienes flexibilidad, puedo ofrecerte la misma habitación del 18 al 20 de Octubre. ¿Te serviría alguna de estas opciones?"*
- **CA5 - Continuidad del Flujo:** Si el usuario acepta una de las fechas sugeridas, el bot debe ser capaz de continuar el flujo normal hacia la cotización (US-5) y el pago (US-4) sin obligarlo a empezar la conversación desde cero.

# US-8: Intervención manual y derivación a operador humano (Handover)

## 📖 Descripción
> **Como** huésped,
> **quiero** poder solicitar asistencia humana cuando el bot no comprenda mi solicitud o tenga un requerimiento especial,
> **para** recibir atención personalizada por parte del hotel sin tener que cambiar de aplicación.
> 
> *(Adicional: **Como** administrador, **quiero** poder visualizar los chats activos y tomar el control de la conversación desde el panel, **para** asistir al huésped directamente).*

---

## ✅ Criterios de Aceptación

- **CA1 - Derivación Automática:** Si el huésped solicita explícitamente hablar con un humano, Chamber debe responder con un mensaje de transición (ej. *"Te pondré en contacto con un recepcionista, aguarda un momento por favor"*) y cambiar automáticamente el estado de la sesión para silenciarse.
- **CA2 - Aislamiento del Bot (Mute):** Mientras la conversación esté en modo "Humano", el bot no debe procesar ni intentar responder a ningún mensaje que envíe el huésped, evitando pisarse con las respuestas del administrador.
- **CA3 - Interfaz de Operador:** El administrador debe poder entrar al panel (React), ver el historial completo de la conversación entre el huésped y el bot (para tener contexto), y escribir un mensaje que llegará al Telegram del usuario.
- **CA4 - Reactivación del Bot:** Una vez resuelta la consulta manual, el administrador debe poder hacer clic en "Devolver al asistente" en el panel. El sistema debe notificar al usuario (ej. *"El operador ha cerrado la consulta, Chamber vuelve a estar a tu disposición"*) y el bot debe volver a responder los mensajes siguientes.
- **CA5 - Notificación de Espera:** (Opcional/Ideal) Si un usuario pide hablar con un humano fuera del horario de atención de la recepción (si lo hubiera), el bot debe advertirle que el personal le responderá a primera hora del día siguiente.

# US-9: Paneles de control del hotel (Operativo y Métricas del Bot)

## 📖 Descripción
> **Como** administrador o personal de recepción,
> **quiero** contar con un panel operativo ("Home") que consolide las alertas de atención inmediata, la ocupación y los próximos ingresos, y con un panel de métricas que muestre el rendimiento del asistente virtual,
> **para** gestionar la operación diaria de un solo vistazo y medir el impacto de la automatización en las ventas y en la carga de trabajo de la recepción.

---

## ✅ Criterios de Aceptación

- **CA1 - Panel operativo (Home):** El panel principal muestra datos reales y actualizados de la operación diaria: alertas de atención inmediata con acceso directo a la vista correspondiente ya filtrada (chats derivados, reservas pendientes, check-ins del día), un mapa de ocupación de los próximos 14 días por habitación (confirmada, pendiente o libre), el detalle de los próximos check-ins con una marca cuando la reserva fue generada por Chamber, y los ingresos del mes junto con la tasa de ocupación en moneda local.

- **CA2 - Métricas del bot:** El panel de métricas muestra el impacto de Chamber: el porcentaje de reservas cerradas y pagadas de forma autónoma por el bot frente a las cargadas manualmente, la tasa de conversaciones derivadas a un operador humano y el monto total cobrado de forma automatizada con Mercado Pago. Los valores se actualizan al cambiar el filtro de período (por ejemplo, "Últimos 7 días" o "Histórico").

- **CA3 - Seguridad:** Ambos paneles solo son accesibles para usuarios autenticados. El panel de métricas es exclusivo del rol Administrador.