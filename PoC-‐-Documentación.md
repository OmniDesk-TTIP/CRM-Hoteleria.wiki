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

## ✅ Criterios de Aceptación

- **CA1 - Respuesta a consultas frecuentes:** El bot, integrado en Telegram, se presenta como "Chamber" (el conserje digital impulsado por IA) y responde las 24 hs con información correcta y precisa sobre el hotel: horarios de check-in y check-out, gastronomía, instalaciones y conectividad (Wi-Fi, estacionamiento, piscina, gimnasio), políticas (no fumar, mascotas, cancelaciones), ubicación y traslados.

- **CA2 - Si la consulta no puede resolverse con la información disponible, Chamber no inventa datos:** responde con un mensaje predeterminado indicando que no cuenta con esa información e informa que la recepción atiende las 24 hs, todos los días, con personal bilingüe.

# US-2: Consultar disponibilidad para hospedarse

## 📖 Descripción
> **Como** huésped,
> **quiero** indicarle al bot mis fechas de viaje y preferencias (tipo de habitación y cantidad de personas),
> **para** saber qué opciones hay disponibles en la base de datos.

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

## ✅ Criterios de Aceptación

- **CA1 - Generación y Accesibilidad:** El bot debe generar correctamente una URL de pago válida y entregarla en Telegram de forma que el usuario pueda abrirla directamente en su navegador.
- **CA2 - Integridad de la Cotización:** El checkout de Mercado Pago debe mostrar claramente el concepto (ej. "Seña Reserva - Chamber IA") y el monto exacto calculado previamente.
- **CA3 - Redirección y Comprobante (Frontend):** Tras completar el pago, el usuario debe ser redirigido automáticamente a la vista de éxito del hotel, donde podrá visualizar la confirmación y descargar su comprobante.
- **CA4 - Procesamiento y Estado (Webhook):** El endpoint debe validar los eventos entrantes y actualizar la reserva en la base de datos únicamente a "Confirmada" cuando el estado del pago sea "Aprobado", evitando peticiones falsas o doble reserva.
- **CA5 - Confirmación Proactiva:** Tras realizar el pago exitoso, el usuario debe recibir un mensaje automático del asistente confirmando el éxito de la reserva, en paralelo a la vista del navegador.
- **CA6 - Contingencia de API:** Si la API de Mercado Pago no responde al intentar generar el link, el bot debe informar amablemente que hubo un problema técnico y sugerir intentar más tarde.