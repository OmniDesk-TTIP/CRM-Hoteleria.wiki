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