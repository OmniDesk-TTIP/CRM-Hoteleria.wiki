## Diagrama de arquitectura — US-8: Intervención manual y derivación a operador humano (Handover)

```mermaid
flowchart TB
  classDef own fill:#1f3a5f,stroke:#7aa7e0,color:#fff
  classDef ext fill:#5a3b1f,stroke:#e0a97a,color:#fff
  classDef db fill:#244d2c,stroke:#7ae08a,color:#fff

  subgraph GUEST["Dispositivo del huésped"]
    TGAPP["App de Telegram"]:::ext
  end

  TGAPI["Telegram Bot API<br/>(tercero)"]:::ext
  GEM["Google Gemini API<br/>gemini-flash-lite-latest + gemini-embedding-2<br/>(tercero)"]:::ext

  subgraph BROWSER["Navegador del operador — front React desplegado en Vercel (front/src)"]
    subgraph UI["Vista"]
      CP["pages/admin/ChatsPage.tsx"]:::own
      CW["components/admin/chat/ChatWindow.tsx<br/>ChatComposer.tsx"]:::own
      HC["components/admin/chat/HandoverControls.tsx"]:::own
    end
    subgraph CLI["Lógica de cliente"]
      UCC["hooks/useChatConversation.ts"]:::own
      CS["services/chat.service.ts"]:::own
      API["config/api.ts (apiClient axios)"]:::own
      SP["context/SocketProvider.tsx"]:::own
      PR["components/auth/ProtectedRoute.tsx<br/>context/AuthProvider.tsx"]:::own
    end
  end

  subgraph SERVER["Servidor NestJS (back/src)"]
    subgraph ENTRY["Entrada (controllers / handlers)"]
      TU["modules/telegram/telegram.update.ts<br/>TelegramUpdate.onMessage"]:::own
      CC["modules/chat/chat.controller.ts<br/>ChatController"]:::own
      CG["modules/chat/chat.gateway.ts<br/>ChatGateway (/ws/chats)"]:::own
    end
    subgraph SEC["Seguridad"]
      JG["modules/auth/auth.guard.ts<br/>JwtAuthGuard + RolesGuard"]:::own
      WG["modules/chat/ws-jwt.guard.ts<br/>WsJwtGuard"]:::own
    end
    subgraph DOM["Dominio / servicios"]
      HD["modules/chat/handover.detector.ts<br/>detectHumanRequest / isUnresolvedReply"]:::own
      CSV["modules/chat/chat.service.ts<br/>ChatService"]:::own
      SH["modules/supportHours/supportHours.service.ts<br/>SupportHoursService"]:::own
      RAG["modules/rag/rag.service.ts<br/>RagService.askQuestion"]:::own
    end
    subgraph PERS["Persistencia"]
      CR["modules/chat/chat.repository.ts<br/>ChatRepository (MikroORM)"]:::own
    end
  end

  subgraph DBN["PostgreSQL + pgvector (back/docker-compose.yml)"]
    ENT["ChatSession.entity.ts · ChatMessage.entity.ts · User.entity.ts"]:::db
  end

  %% Flujo A: el huésped pide hablar con una persona
  TGAPP -->|"A1. 'quiero hablar con una persona'"| TGAPI
  TGAPI -->|"A2. update (Telegraf)"| TU
  TU -->|"A3. recordIncomingMessage"| CSV
  TU -->|"A4. detectHumanRequest"| HD
  TU -->|"A5. requestHandover(GUEST_REQUEST)"| CSV
  CSV -->|"A6. getAvailability"| SH
  CSV -->|"A7. status = WAITING_HUMAN"| CR
  CR --> ENT
  CSV -->|"A8. emitMessage / emitStatus"| CG
  CG -.->|"A9. evento chat:status (Socket.IO)"| SP
  TU -.->|"A10. respuesta de transición"| TGAPI
  TU -->|"si NO está silenciado"| RAG
  RAG --> GEM

  %% Flujo B: el operador toma el control y responde
  HC --> UCC
  CW --> UCC
  CP --> UCC
  UCC --> CS --> API
  PR -.->|"B0. token JWT"| API
  API -->|"B1. POST /chats/:id/takeover · POST /chats/:id/messages"| JG
  JG --> CC
  CC -->|"B2. takeOver / sendOperatorMessage"| CSV
  CSV -->|"B3. bot.telegram.sendMessage"| TGAPI
  TGAPI --> TGAPP
  CSV -->|"B4. persiste mensaje y estado HUMAN"| CR
  SP -->|"handshake con token"| WG
  WG --> CG

  %% Flujo C: devolver al bot
  CC -->|"C1. POST /chats/:id/release → releaseToBot (status = BOT)"| CSV
```