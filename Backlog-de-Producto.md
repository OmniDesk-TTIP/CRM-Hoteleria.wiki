# [5] US-1: Resolver dudas frecuentes mediante chat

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


# [8] US-2: Consultar disponibilidad para hospedarse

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

# [5] US-5: Cotizar y Confirmar Reserva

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