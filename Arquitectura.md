## Diagrama de arquitectura — Resolver dudas frecuentes mediante chat
<img width="1800" height="1303" alt="diagrama" src="https://github.com/user-attachments/assets/0e1a5903-b201-4781-9fcb-b4bded8cf1f3" />

## Componentes del diagrama

**App de Telegram (huésped):** interfaz del huésped, donde escribe sus consultas y recibe las respuestas. Es de terceros.

**TelegramUpdate:** recibe el mensaje del huésped, coordina el resto del flujo (guardar, consultar a la IA, responder) y envía la respuesta por Telegram.

**ChatService:** crea la sesión de cada huésped y guarda sus mensajes y las respuestas del bot.

**ChatRepository:** lee y escribe en la base de datos las sesiones y los mensajes del chat.

**RagService:** convierte la pregunta en un vector, recupera los fragmentos de información más parecidos y arma el prompt para que Gemini genere la respuesta de Chamber. También divide y vectoriza los textos nuevos para la base de conocimiento.

**RagRepository:** busca en la base los 3 fragmentos más similares a la pregunta (búsqueda por similitud en pgvector) y guarda los fragmentos nuevos.

**RagSeederService:** al iniciar la aplicación, carga la información del hotel desde `knowledge.json` si la base de conocimiento está vacía.

**RagController:** expone `POST /rag/ingest` para que un administrador agregue información al bot. Está protegido con `RolesGuard` (solo `ADMIN`).

**PostgreSQL + pgvector:** base de datos del sistema. Guarda los fragmentos con sus vectores (`document`) y las conversaciones (`chat_sessions`, `chat_messages`).

**Telegram Bot API:** entrega al backend los mensajes del huésped y envía las respuestas del bot. Es de terceros.

**Google Gemini API:** genera los vectores (`gemini-embedding-2`) y redacta la respuesta de Chamber (`gemini-flash-lite-latest`). Es de terceros.