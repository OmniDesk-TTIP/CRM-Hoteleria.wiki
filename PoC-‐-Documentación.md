# Resumen Ejecutivo: Prueba de Concepto (POC)

## 📌 Resumen ejecutivo
En esta primera iteración, el objetivo principal fue desarrollar y validar la **Prueba de Concepto (POC)** de OmniDesk, demostrando la viabilidad técnica del flujo completo de atención automatizada. El foco estuvo puesto en lograr que el asistente conversacional ("Chamber") no solo respondiera dudas frecuentes, sino que pudiera consultar disponibilidad, generar una reserva y concretar el inicio del proceso de pago mediante una pasarela externa, todo orquestado desde un backend propio.

## 🚀 Qué se agregó/modificó en esta iteración
Durante esta fase inicial, se sentaron las bases arquitectónicas y se implementaron las siguientes funcionalidades core:

*   **Infraestructura Base:** Configuración inicial del proyecto, levantando el entorno backend con **NestJS** y estableciendo la conexión a la base de datos **PostgreSQL**.
*   **Integración de Telegram y LLM:** Registro del bot, configuración del Webhook para la ingesta de mensajes e integración del SDK de Gemini con el contexto base para dar personalidad a Chamber y resolver consultas (US-1).
*   **Disponibilidad y Toma de Reservas:** Implementación de la lógica para que el bot interprete fechas solicitadas, consulte el inventario libre en la base de datos, ofrezca las habitaciones al huésped y registre la reserva de manera preliminar.
*   **Integración de Pagos (Mercado Pago):** Desarrollo del servicio de cobros conectado a la API de Mercado Pago. El sistema calcula automáticamente el 30% del valor total de la estadía en concepto de seña y devuelve un link de pago seguro (*init_point*) directamente en el chat de Telegram.

## ⚖️ Qué decisiones tuvieron que tomar

*   **Manejo de Pagos en la POC:** Se decidió incluir la pasarela de pagos desde esta etapa temprana para mitigar el riesgo técnico más alto del flujo de ventas. Se determinó utilizar estrictamente el entorno Sandbox de Mercado Pago para probar la generación de los links sin transaccionar dinero real.
*   **Cálculo Dinámico de la Seña:** En lugar de operar con montos fijos, se tomó la decisión arquitectónica de calcular dinámicamente el 30% del total en el backend al momento de estructurar la *Preference*, asegurando que el concepto y el precio en el checkout coincidan exactamente con la cotización ofrecida por el bot.
*   **Spike Técnico (Webhooks vs Polling):** Se investigó el mecanismo óptimo para la ingesta de mensajes desde Telegram. Se descartó el método de *Long Polling* por su ineficiencia en producción y se adoptó una arquitectura basada en **Webhooks**, requiriendo el uso de túneles inversos (Ngrok) para exponer el entorno de desarrollo local.
*   **Priorización de la Interfaz:** Se decidió dejar fuera del alcance de la POC la construcción del Front-End administrativo (Dashboard en React). Todo el esfuerzo de la iteración se destinó a garantizar que el flujo conversacional y transaccional (End-to-End del huésped) funcionara de manera fluida y sin interrupciones.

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