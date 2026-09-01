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
