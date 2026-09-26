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