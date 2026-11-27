## Diagrama de clases — Modelo de negocio

<img width="100%" alt="Diagrama de clases del modelo de negocio de OmniDesk" src="images/diagrama-clases.png" />

🔗 **[Abrir en Excalidraw](https://excalidraw.com/#json=LO2ZyjSZMxzmsgNCxiEx_,7aOVlPuXhJSU1bZ9ZYjTxg)** · [Descargar el archivo `.excalidraw`](images/diagrama-clases.excalidraw)

El diagrama muestra solo los objetos propios del negocio y sus atributos más relevantes. Quedan afuera los componentes arquitecturales (controllers, services, repositories) y las entidades técnicas: refresh tokens, fragmentos y documentos de la base de conocimiento del RAG, estado del flujo de reserva del bot, fotos y configuración de horarios.

## Cómo leerlo

**Multiplicidades:** se indican en cada extremo de la relación (`1`, `0..1`, `*`). Por ejemplo, una `Reservation` tiene una sola `Room`, pero una `Room` tiene muchas reservas a lo largo del tiempo.

**Líneas punteadas:** son dependencias lógicas que no tienen clave foránea en la base: el vínculo por `telegramUserId`, la política de cancelación que se copia a la reserva al cancelar y los ítems del menú que se copian al pedido de room service.

**Colores:** agrupan las clases por área del negocio (alojamiento, cuenta de estadía, servicios, conversación y personal).
