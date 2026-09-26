# US-1: Resolver dudas frecuentes mediante chat

## 📖 Descripción
> **Como** potencial huésped,
> **quiero** interactuar con el asistente virtual del hotel directamente a través de Telegram,
> **para** resolver mis dudas (horarios, check-in, políticas, servicios) de manera inmediata y desde una aplicación que ya uso cotidianamente.

---

## 📋 Subtareas

- [ ] Registrar el bot en Telegram y configurar los tokens en las variables de entorno.
- [ ] **Backend:** Ingesta de la Base de Conocimiento. Cargar y estructurar las reglas del hotel (políticas, horarios de check-in/out, servicios, Wi-Fi) en el contexto del modelo, mediante la configuración de un servicio RAG (*Retrieval-Augmented Generation*) con embeddings.
- [ ] **Backend:** Desarrollar método para recibir los mensajes entrantes (configurar el webhook de Telegram).
- [ ] **Backend:** Conectar la respuesta de la IA con la API de envío de mensajes de Telegram.
- [ ] **Testing:** Tests unitarios para el servicio del bot (mockeando las peticiones entrantes de Telegram como las respuestas de la IA).

---

## ✅ Criterios de Aceptación

- **CA1 - Identidad y Disponibilidad:** El bot debe estar integrado correctamente en Telegram, presentarse formalmente como "Chamber" (el conserje digital impulsado por IA) y responder de manera continua (24/7).

- **CA2 - Consultas sobre Horarios de Estadía:** Cuando un usuario pregunte sobre ingresos o salidas, Chamber debe responder utilizando los siguientes parámetros exactos:
  - **Check-in:** a partir de las 13:00 hs.
  - **Check-out:** hasta las 11:00 hs.

- **CA3 - Consultas sobre Gastronomía:** Chamber debe informar correctamente sobre las opciones de comida basándose en estas reglas:
  - **Desayuno buffet incluido:** Lun-Vie (07:00 a 10:00) y Fines de semana/Feriados (07:30 a 11:00) en planta baja.
  - **Restaurante a la carta:** 12:30 a 23:00 hs (con opciones infantiles, celíacas y vegetarianas).
  - **Room Service:** 24 hs (con menú nocturno limitado de 23:00 a 06:00).

- **CA4 - Consultas sobre Instalaciones y Conectividad:** El asistente debe proveer información precisa sobre:
  - **Wi-Fi:** Gratis, Chamber debe informar cuál es la red Wi-Fi con su respectiva clave.
  - **Estacionamiento:** Gratuito y sin necesidad de reserva.
  - **Piscina y Gimnasio:** En planta baja, abiertos de 08:00 a 22:00 hs.

- **CA5 - Consultas sobre Políticas del Hotel:** Ante preguntas sobre normas, Chamber debe advertir sobre:
  - Estricta política de "No Fumar" con multa de 150 USD por infracción.
  - **Mascotas:** Pet Friendly.
  - **Cancelaciones:** Gratis hasta 48 horas antes del check-in; luego se cobra la primera noche.

- **CA6 - Consultas sobre Ubicación y Traslados:** Chamber debe indicar que el hotel es céntrico (a 4 cuadras de la plaza principal) y ofrecer la información del transfer al aeropuerto (costo de 35 USD, requiere reserva con 24 hs en recepción).

- **CA7 - Derivación o Fuera de Dominio (Fallback):** Si el usuario hace una consulta que Chamber no puede resolver con la información base, el asistente debe informar que la recepción física está abierta las 24 horas, los 7 días de la semana, con personal bilingüe (español e inglés) dispuesto a ayudarle.


# US-2: Consultar disponibilidad para hospedarse

## 📖 Descripción
> **Como** huésped,
> **quiero** indicarle al bot mis fechas de viaje y preferencias (tipo de habitación y cantidad de personas),
> **para** saber qué opciones hay disponibles en la base de datos.

---

## 📋 Subtareas

- [ ] **Backend:** Crear el modelo SQL (entidades) para Habitaciones y Disponibilidad.
- [ ] **Backend:** Persistencia en SQL de la conversación con el cliente/huésped.
- [ ] **IA / Flujo:** Desarrollar el flujo conversacional en Telegram para capturar de forma ordenada: Fecha Desde, Fecha Hasta y Tipo de Servicio (Doble, Triple, etc.).
- [ ] **Backend:** Chequeo de disponibilidad en base de datos SQL.
- [ ] **Backend:** Persistencia de reserva en DB.
- [ ] **Testing:** Testeo de la lógica de disponibilidad.

---

## ✅ Criterios de Aceptación

- **CA1 - Comprensión y Consulta:** El bot logra extraer correctamente las fechas y preferencias del lenguaje natural del usuario, consulta la base de datos SQL y responde con las opciones de habitaciones disponibles.
- **CA2 - Prevención de Overbooking:** El sistema debe asegurar que no se puedan generar dos reservas de una misma habitación para la misma fecha a dos o más huéspedes distintos (manejo de concurrencia en la base de datos).
- **CA3 - Tolerancia a fallos (Fallback de IA):** Si el servicio de Gemini da error o agota el tiempo de espera (timeout), el bot debe capturar la excepción y emitir una respuesta momentánea o de contingencia al usuario para no interrumpir abruptamente la experiencia.

# US-3: Cotizar y Confirmar Reserva

## 📖 Descripción
> **Como** futuro huésped,
> **quiero** obtener la cotización detallada de mis preferencias de estadía,
> **para** conocer el costo total, la seña y poder confirmar mi reserva.

---

## 📋 Subtareas

- [ ] **Backend:** Crear un `ReservationService` que reciba las fechas y el `basePrice` de la habitación, y calcule la cantidad de noches reales, el precio total y el monto exacto de la seña.
- [ ] **Backend / Integración:** Preparar el formato de salida numérico del servicio para que sea directamente compatible con la futura generación de la preferencia de pago en el sandbox de Mercado Pago.
- [ ] **IA / Flujo:** Actualizar el orquestador para que inyecte el resultado del `ReservationService` en el prompt de Gemini, logrando que "Chamber" comunique el precio de forma natural dentro de la conversación en Telegram.
- [ ] **Testing:** Escribir tests unitarios exclusivos para el `ReservationService`, verificando casos especiales (ej. cálculo correcto de noches si el check-in y check-out cruzan de mes o año).

---

## ✅ Criterios de Aceptación

- **CA1 - Precisión del Cálculo:** El bot debe calcular correctamente la cantidad de noches reales y multiplicarlas por la tarifa base de la habitación solicitada, aplicando luego el porcentaje exacto para la seña.
- **CA2 - Presentación de la Información:** El mensaje de respuesta en Telegram debe desglosar claramente los montos, mostrando la moneda correspondiente e indicando de forma separada cuál es el Total y cuál es el Adelanto/Seña requerido.
- **CA3 - Condición de Disponibilidad:** El bot debe aclarar en el mensaje que la cotización está sujeta a disponibilidad y que la habitación no está bloqueada hasta que no se impacte el pago.
- **CA4 - Manejo de Fechas Ilógicas:** Si el huésped solicita fechas inconsistentes (ej. fecha de check-out anterior a la de check-in), el sistema no debe lanzar un error 500; el bot debe detectarlo y pedir amablemente que corrija las fechas.
- **CA5 - Llamado a la Acción:** Al finalizar de entregar la cotización, el asistente debe preguntar proactivamente al usuario si desea confirmar la reserva para proceder con el pago, manteniendo activo el flujo conversacional.

# US-4: Pago seguro y confirmación automática de reserva

## 📖 Descripción
> **Como** huésped,
> **quiero** recibir un link de pago seguro para abonar la seña de mi estadía y obtener una confirmación automática en Telegram,
> **para** completar mi transacción fácilmente y tener la seguridad absoluta de que mi reserva quedó registrada.

---

## 📋 Subtareas

- [ ] **Backend:** Configurar el SDK de Mercado Pago y las variables de entorno (exclusivamente credenciales de Sandbox).
- [ ] **Backend:** Crear un servicio en NestJS para estructurar y solicitar la creación de la `Preference` (mapeando monto, moneda y título de la cotización).
- [ ] **Backend:** Configurar las `back_urls` en la preferencia de pago para que Mercado Pago redirija al usuario a la aplicación frontend una vez finalizada la transacción.
- [ ] **Frontend:** Desarrollar una vista de "Pago Exitoso" que reciba la redirección, muestre un mensaje de confirmación visual y ofrezca un botón para descargar el comprobante de la reserva.
- [ ] **IA / Flujo:** Conectar la confirmación previa del huésped para que Chamber solicite el `init_point` y lo envíe en un formato amigable (ej. botón inline en Telegram).
- [ ] **Backend:** Desarrollar un endpoint público (Webhook IPN) para recibir las notificaciones de cambio de estado desde Mercado Pago.
- [ ] **Backend:** Implementar la lógica para actualizar el estado de la reserva en la base de datos SQL (de "Pendiente" a "Confirmada") al recibir un webhook de pago `approved`.
- [ ] **IA / Flujo:** Desarrollar la lógica para emitir un mensaje proactivo hacia el `chat_id` del usuario confirmando el éxito de la operación.

---

## ✅ Criterios de Aceptación

- **CA1 - Generación y Accesibilidad:** El bot debe generar correctamente una URL de pago válida y entregarla en Telegram de forma que el usuario pueda abrirla directamente en su navegador.
- **CA2 - Integridad de la Cotización:** El checkout de Mercado Pago debe mostrar claramente el concepto (ej. "Seña Reserva - Chamber IA") y el monto exacto calculado previamente.
- **CA3 - Redirección y Comprobante (Frontend):** Tras completar el pago, el usuario debe ser redirigido automáticamente a la vista de éxito del hotel, donde podrá visualizar la confirmación y descargar su comprobante.
- **CA4 - Procesamiento y Estado (Webhook):** El endpoint debe validar los eventos entrantes y actualizar la reserva en la base de datos únicamente a "Confirmada" cuando el estado del pago sea "Aprobado", evitando peticiones falsas o doble reserva.
- **CA5 - Confirmación Proactiva:** Tras realizar el pago exitoso, el usuario debe recibir un mensaje automático del asistente confirmando el éxito de la reserva, en paralelo a la vista del navegador.
- **CA6 - Contingencia de API:** Si la API de Mercado Pago no responde al intentar generar el link, el bot debe informar amablemente que hubo un problema técnico y sugerir intentar más tarde.

# US-5: Gestión de reservas en el panel de administración

## 📖 Descripción
> **Como** administrador del hotel,
> **quiero** visualizar, crear manualmente, editar y eliminar/cancelar reservas desde el panel centralizado,
> **para** mantener el control total de la ocupación, gestionar reservas telefónicas o presenciales, y corregir eventualidades operativas.

---

## 📋 Subtareas

- [ ] **Backend (Read):** Desarrollar un endpoint GET (`/reservations`) en NestJS con paginación, ordenamiento y filtros (por estado y fecha) consultando a la base de datos en PostgreSQL.
- [ ] **Backend (Create):** Crear un endpoint POST (`/reservations`) para cargar reservas manuales, validando disponibilidad de la habitación previamente.
- [ ] **Backend (Update):** Desarrollar un endpoint PATCH/PUT (`/reservations/:id`) para modificar datos de una reserva existente (fechas, cantidad de personas, estado de pago).
- [ ] **Backend (Delete):** Implementar un endpoint DELETE (`/reservations/:id`) para cancelar o eliminar una reserva (idealmente un *soft delete* o cambio de estado a "Cancelada" para no perder el historial).
- [ ] **Frontend (Read):** Crear la vista principal con la tabla de reservas en React, incorporando *badges* de estado por color y filtros de búsqueda.
- [ ] **Frontend (Create/Update):** Desarrollar formularios (modales o vistas dedicadas) para la creación y edición manual de reservas, incluyendo validación de campos obligatorios.
- [ ] **Frontend (Delete):** Agregar botones de acción en la tabla con modales de confirmación tipo "warning" antes de ejecutar la cancelación/eliminación.
- [ ] **Seguridad (Fullstack):** Asegurar que todas las rutas del frontend y los endpoints del backend estén protegidos exclusivamente para el rol `Administrador`.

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

## 📋 Subtareas

- [ ] **Backend (Entidad):** Crear el modelo/entidad de `Room` en PostgreSQL definiendo campos clave: número/nombre, tipo (Doble, Suite, etc.), capacidad máxima, precio base (`basePrice`) y estado (`isActive`).
- [ ] **Backend (Endpoints):** Desarrollar los endpoints del CRUD en NestJS (`GET`, `POST`, `PATCH`, `DELETE` sobre `/rooms`).
- [ ] **Backend (Lógica de Negocio):** Implementar validaciones en la creación para evitar números de habitación duplicados y asegurar que los precios sean valores positivos.
- [ ] **Backend (Seguridad):** Proteger todos los endpoints del controlador de habitaciones con el *AuthGuard* para que solo acceda el administrador.
- [ ] **Frontend (Read):** Diseñar y maquetar la vista de "Inventario" en React, mostrando una tabla o grilla con todas las habitaciones y sus características.
- [ ] **Frontend (Create/Update):** Crear el formulario (modal o página) para cargar nuevas habitaciones o actualizar los precios de las existentes.
- [ ] **IA / Backend (Integración):** Actualizar el servicio de disponibilidad para que Chamber consulte únicamente las habitaciones donde `isActive` sea `true`.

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

## 📋 Subtareas

- [ ] **Backend (Consultas SQL):** Desarrollar un algoritmo o query en el servicio de disponibilidad que, al no encontrar la fecha exacta, busque bloques de noches libres (iguales a la cantidad solicitada) hacia atrás y hacia adelante de la fecha original (ej. margen de +/- 7 días).
- [ ] **Backend (Lógica):** Limitar la cantidad de alternativas que retorna el servicio (ej. devolver un máximo de 2 o 3 opciones más cercanas) para no sobrecargar el prompt ni abrumar al usuario.
- [ ] **IA / Flujo (System Prompt):** Ajustar las instrucciones de Gemini para que sepa interpretar este escenario: si recibe "disponibilidad: false" pero viene acompañado de un array de "alternativas", debe cambiar su tono a uno empático y ofrecer esas fechas.
- [ ] **Testing:** Escribir tests unitarios específicamente para el motor de sugerencias (ej. verificar que si pido 3 noches el 15/10, y está lleno, me ofrezca del 12/10 al 15/10 o del 18/10 al 21/10 si están libres).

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

## 📋 Subtareas

- [ ] **Backend (Estado de Sesión):** Agregar un campo de estado en la base de datos para la sesión del chat del usuario (ej. `isBotMuted` o `chatStatus: 'BOT' | 'HUMAN'`).
- [ ] **IA / Flujo (Detección de Intención):** Configurar el prompt o la lógica del orquestador para detectar frases como "hablar con un humano", "recepcionista", o detectar si la IA falla repetidas veces en entender al usuario (Fallback prolongado).
- [ ] **Backend (Lógica de Muteo):** Modificar el webhook de entrada de Telegram para que, si el chat está en estado `HUMAN`, el mensaje entrante se guarde en la base de datos pero **NO** se envíe a Gemini.
- [ ] **Backend (Mensajería Manual):** Crear un endpoint POST (`/chats/:chatId/messages`) para que el administrador pueda enviar un mensaje de texto desde el panel de NestJS hacia la API de Telegram del huésped.
- [ ] **Frontend (Live Chat):** Crear una vista de "Mensajes/Chat" en el panel de React que consuma el historial de la conversación, permitiendo al administrador leer qué habló el bot con el huésped.
- [ ] **Frontend (Controles de Intervención):** Implementar un botón tipo *Toggle* en la vista de chat del administrador para "Tomar el control" (silencia al bot) y "Cerrar ticket / Devolver al bot" (reactiva a Chamber).

---

## ✅ Criterios de Aceptación

- **CA1 - Derivación Automática:** Si el huésped solicita explícitamente hablar con un humano, Chamber debe responder con un mensaje de transición (ej. *"Te pondré en contacto con un recepcionista, aguarda un momento por favor"*) y cambiar automáticamente el estado de la sesión para silenciarse.
- **CA2 - Aislamiento del Bot (Mute):** Mientras la conversación esté en modo "Humano", el bot no debe procesar ni intentar responder a ningún mensaje que envíe el huésped, evitando pisarse con las respuestas del administrador.
- **CA3 - Interfaz de Operador:** El administrador debe poder entrar al panel (React), ver el historial completo de la conversación entre el huésped y el bot (para tener contexto), y escribir un mensaje que llegará al Telegram del usuario.
- **CA4 - Reactivación del Bot:** Una vez resuelta la consulta manual, el administrador debe poder hacer clic en "Devolver al asistente" en el panel. El sistema debe notificar al usuario (ej. *"El operador ha cerrado la consulta, Chamber vuelve a estar a tu disposición"*) y el bot debe volver a responder los mensajes siguientes.
- **CA5 - Notificación de Espera:** (Opcional/Ideal) Si un usuario pide hablar con un humano fuera del horario de atención de la recepción (si lo hubiera), el bot debe advertirle que el personal le responderá a primera hora del día siguiente.

# US-9: Panel de Control Operativo (Dashboard Home)

## 📖 Descripción
> **Como** administrador o personal de recepción,
> **quiero** visualizar un panel principal ("Home") que consolide alertas de atención inmediata, el mapa visual de ocupación y los próximos ingresos,
> **para** gestionar la operación diaria del hotel de un solo vistazo sin tener que navegar por múltiples pantallas.

---

## 📋 Subtareas

- [ ] **Backend (Agregación de Alertas):** Crear un endpoint que devuelva los contadores en tiempo real para la sección "Requiere atención" (ej. chats en estado `HUMAN`, reservas en estado `PENDING`, y check-ins cuya fecha de inicio sea igual a `HOY`).
- [ ] **Backend (Matriz de Ocupación):** Desarrollar un servicio que construya la matriz temporal de los próximos 14 días, cruzando el inventario de habitaciones con las fechas de las reservas activas para determinar qué bloque está libre u ocupado.
- [ ] **Backend (KPIs Financieros):** Crear las consultas SQL para la sección "Ingresos", calculando la suma de pagos del mes en curso, la tarifa promedio por noche y el porcentaje de ocupación mensual.
- [ ] **Frontend (Maquetado Grid):** Diseñar el layout base en React dividiendo la pantalla en las 4 tarjetas principales respetando la paleta de colores corporativa (Dark theme).
- [ ] **Frontend (Componente Heatmap):** Desarrollar el calendario visual interactivo ("Ocupación próximos 14 días") aplicando el código de colores estipulado (Amarillo sólido: Confirmada, Rayado: Pendiente, Libre, Rojo: Mantenimiento).
- [ ] **Frontend (Navegación Rápida):** Configurar los botones de acción ("Atender", "Ver chats", "Revisar", "Ver llegadas", "Ver todas") para que redirijan dinámicamente a las vistas correspondientes aplicando los filtros necesarios.

---

## ✅ Criterios de Aceptación

- **CA1 - Alertas Interactivas (Call to Action):** La tarjeta de "Requiere atención" debe mostrar conteos reales actualizados. Al hacer clic en los botones de acción (ej. "Revisar" en Pendientes de Pago), el sistema debe redirigir a la vista de Reservas filtrando automáticamente por ese estado.
- **CA2 - Mapa de Ocupación a 14 días:** La grilla visual debe representar fielmente la disponibilidad real. Las celdas deben coincidir exactamente con las fechas de reserva y reflejar el estado correcto (Confirmada, Pendiente o Libre) para cada número de habitación de la lista lateral.
- **CA3 - Detalle de Próximos Check-ins:** La lista inferior izquierda debe mostrar las llegadas inminentes, indicando claramente el nombre del huésped, las fechas, la habitación asignada y un *badge* visual si la reserva fue originada por la IA (ej. etiqueta "• Chamber (Bot)").
- **CA4 - Indicadores Financieros y Rendimiento:** La tarjeta de "Ingresos" debe calcular con precisión los montos recaudados en el mes actual y la tasa de ocupación (noches vendidas sobre total de noches disponibles), formateando los valores en moneda local ($).

# US-10: Dashboard de Métricas y Rendimiento del Bot

## 📖 Descripción
> **Como** administrador del hotel,
> **quiero** visualizar un panel principal con estadísticas sobre la interacción de los huéspedes y las ventas del bot,
> **para** medir el impacto de la automatización en los ingresos y evaluar la carga de trabajo de la recepción.

---

## 📋 Subtareas

- [ ] **Backend (Consultas de Agregación):** Crear un endpoint `GET /statistics` en NestJS que ejecute consultas SQL agrupadas (COUNT, SUM, GROUP BY) para obtener los KPIs del hotel.
- [ ] **Backend (Métricas de Ventas):** Calcular el porcentaje y la cantidad de reservas confirmadas según su origen (`origin = 'TELEGRAM_BOT'` vs `'MANUAL'`).
- [ ] **Backend (Métricas de Atención):** Calcular la "Tasa de Derivación" contando el total de sesiones de Telegram vs. las sesiones que pasaron al estado `HUMAN`.
- [ ] **Backend (Métricas Financieras):** Sumar el total de pagos acreditados originados por los links de Mercado Pago generados automáticamente.
- [ ] **Frontend (Vista Dashboard):** Crear la pantalla de "Inicio/Dashboard" en React como la vista por defecto al iniciar sesión.
- [ ] **Frontend (Componentes Visuales):** Implementar tarjetas de resumen (KPI Cards) para los números grandes y, opcionalmente, integrar una librería ligera (como Recharts o Chart.js) para mostrar un gráfico de torta (Bot vs Manual).
- [ ] **Frontend (Filtros de Tiempo):** Agregar un selector para que el administrador pueda ver las métricas de "Este mes", "Últimos 7 días" o "Histórico".

---

## ✅ Criterios de Aceptación

- **CA1 - Tasa de Ventas (Conversión):** El panel debe mostrar claramente qué porcentaje del total de reservas del mes fueron cerradas y pagadas de forma autónoma por Chamber.
- **CA2 - Tasa de Intervención (Handover):** Se debe visualizar un indicador que muestre cuántas conversaciones requirieron que un operador humano tome el control, permitiendo evaluar si la IA está resolviendo la mayoría de las dudas.
- **CA3 - Ingresos Generados:** El dashboard debe mostrar el monto total recaudado de manera automatizada (mediante la integración con Mercado Pago) para evidenciar el retorno de inversión del bot.
- **CA4 - Filtros Temporales:** Al cambiar el filtro de fecha (ej. de "Histórico" a "Últimos 7 días"), los números de las tarjetas deben actualizarse dinámicamente llamando al endpoint correspondiente con parámetros de consulta (`query params`).
- **CA5 - Seguridad:** Al igual que el resto de los módulos de gestión, la información de este dashboard debe estar protegida y solo ser visible por un usuario autenticado con rol de Administrador.