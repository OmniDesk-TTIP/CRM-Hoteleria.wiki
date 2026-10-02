## Diagrama de arquitectura — Resolver dudas frecuentes mediante chat
<img width="1800" height="1303" alt="diagrama" src="https://github.com/user-attachments/assets/0e1a5903-b201-4781-9fcb-b4bded8cf1f3" />

## Componentes del diagrama — US-1: Resolver dudas frecuentes mediante chat

El caso testigo es una consulta del huésped por Telegram («¿a qué hora es el check-in?») que Chamber responde con RAG: busca en la base de conocimiento los fragmentos más parecidos a la pregunta y se los pasa a Gemini como contexto. No hay frontend propio en este flujo: el cliente es la app de Telegram.

### Cliente

**App de Telegram (huésped)**: interfaz del huésped. Desde ahí escribe sus consultas y recibe las respuestas de Chamber. Es un componente de terceros, sin código propio en el proyecto.

### Backend (NestJS 11)

**`TelegramUpdate`** (`back/src/modules/telegram/telegram.update.ts`): punto de entrada de los mensajes del huésped. Con `onMessage` recibe el texto desde Telegraf y con `handleGuestMessage` orquesta el flujo: guarda el mensaje, decide si hay que consultar a la IA (no lo hace si el chat está silenciado o el huésped pidió un humano), llama a `RagService.askQuestion`, interpreta la respuesta con `resolveBotReply`, la guarda y la envía al huésped con `ctx.reply`. No contiene lógica de negocio propia: coordina a los demás servicios.

**`ChatService`** (`back/src/modules/chat/chat.service.ts`): maneja la conversación de cada huésped. `getOrCreateSession` obtiene o crea su sesión, y `recordIncomingMessage` y `recordBotMessage` guardan cada mensaje con su rol (`USER` o `BOT`). También lleva el estado de la sesión y el contador de respuestas no resueltas, que se usan en la US-8 (handover).

**`ChatRepository`** (`back/src/modules/chat/chat.repository.ts`): acceso a datos de las conversaciones con MikroORM. Crea la sesión del huésped si no existe (el índice único sobre `telegramUserId` evita duplicados cuando llegan dos mensajes casi simultáneos), crea los mensajes y confirma los cambios en la base con `flush`.

**`RagService`** (`back/src/modules/rag/rag.service.ts`): núcleo de la solución de IA. En `askQuestion` pide a Gemini el embedding de la pregunta, recupera de la base los fragmentos más similares, arma el prompt de Chamber con esos fragmentos como contexto (`buildSystemInstruction`) junto con el historial reciente, y devuelve la respuesta del modelo. Si la respuesta no está en el contexto, el prompt indica que Chamber ofrezca derivar a la recepción. En la carga de conocimiento, `ingestDocument` divide el texto en fragmentos de 1000 caracteres con solape de 200, obtiene el embedding de cada uno y lo guarda.

**`RagRepository`** (`back/src/modules/rag/rag.repository.ts`): acceso a la base de conocimiento. `findSimilar` ejecuta una consulta SQL de similitud sobre la tabla `document` ordenando por distancia entre vectores (`embedding <-> vector`) y devuelve los fragmentos más cercanos (3 en este flujo). `saveDocumentChunk` guarda un fragmento junto con su vector.

**`RagSeederService`** (`back/src/modules/rag/rag.seeder.service.ts`): carga inicial de la base de conocimiento. Al arrancar la aplicación (`onModuleInit`), si la tabla `document` está vacía, lee `back/knowledge.json` (políticas, horarios, servicios del hotel) y lo ingresa con `RagService.ingestDocument`. Si ya hay contenido, no hace nada.

**`RagController`** (`back/src/modules/rag/rag.controller.ts`): expone `POST /rag/ingest`, para que un administrador sume contenido a la base de conocimiento. Está protegido con `@Roles(UserRole.ADMIN)` y `RolesGuard` (`back/src/modules/auth/auth.guard.ts`), ya que escribir ahí cambia lo que Chamber le responde a los huéspedes. En el diagrama es el único punto con control de acceso: el flujo de consulta del huésped llega desde Telegram y no requiere cuenta.

### Persistencia

**PostgreSQL con pgvector** (`back/docker-compose.yml`): base de datos única del sistema. La extensión pgvector permite guardar vectores y buscar por similitud. Este flujo usa tres tablas:

- **`document`** (`Document.entity.ts`): fragmentos de la base de conocimiento (`content`) con su vector de 3072 dimensiones (`embedding`).
- **`chat_sessions`** (`ChatSession.entity.ts`): una fila por huésped, con el estado de su conversación.
- **`chat_messages`** (`ChatMessage.entity.ts`): cada mensaje de la conversación con su rol (`USER`, `BOT`, `SYSTEM` u `OPERATOR`).

### Servicios de terceros

**Telegram Bot API** (`telegraf` y `nestjs-telegraf`): canal de comunicación con el huésped. Entrega al backend los mensajes entrantes y envía las respuestas del bot.

**Google Gemini API** (`@google/generative-ai`): proporciona los dos modelos que usa `RagService`. `gemini-embedding-2` convierte textos (preguntas y fragmentos) en vectores, y `gemini-flash-lite-latest` genera la respuesta de Chamber a partir del contexto recuperado.