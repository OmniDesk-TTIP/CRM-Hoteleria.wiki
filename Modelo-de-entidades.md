## Diagrama de clases — Modelo de negocio

<img width="100%" alt="Diagrama de clases del modelo de negocio de OmniDesk" src="images/diagrama-clases.png" />

🔗 **[Abrir en Excalidraw](https://excalidraw.com/#json=LO2ZyjSZMxzmsgNCxiEx_,7aOVlPuXhJSU1bZ9ZYjTxg)** · [Descargar el archivo `.excalidraw`](images/diagrama-clases.excalidraw)

El diagrama muestra solo los objetos propios del negocio y sus atributos más relevantes. Quedan afuera los componentes arquitecturales (controllers, services, repositories) y las entidades técnicas: refresh tokens, fragmentos y documentos de la base de conocimiento del RAG, estado del flujo de reserva del bot, fotos y configuración de horarios.

## Cómo leerlo

**Multiplicidades:** se indican en cada extremo de la relación (`1`, `0..1`, `*`). Por ejemplo, una `Reservation` tiene una sola `Room`, pero una `Room` tiene muchas reservas a lo largo del tiempo.

**Líneas punteadas:** son dependencias lógicas que no tienen clave foránea en la base: el vínculo por `telegramUserId`, la política de cancelación que se copia a la reserva al cancelar y los ítems del menú que se copian al pedido de room service.

**Colores:** agrupan las clases por área del negocio (alojamiento, cuenta de estadía, servicios, conversación y personal).

## Clases del modelo

**Alojamiento**

- **RoomCategory / Room:** el tipo de habitación (capacidad y precio base) y cada habitación física con su número y estado.
- **Reservation:** la reserva de una habitación para un rango de fechas, con montos, seña, descuento aplicado, datos del huésped y, si corresponde, el reintegro por cancelación.
- **Promotion:** descuento por porcentaje y período, aplicable a habitaciones o al spa.
- **CancellationPolicy:** tramos de reintegro según los días de anticipación. Al cancelar, sus valores se copian a la reserva para que un cambio posterior de la política no altere lo ya calculado.

**Cuenta de estadía**

- **Account:** la cuenta corriente de una reserva confirmada (hay como máximo una por reserva). Se abre al confirmar la reserva y se cierra con el checkout.
- **AccountEntry:** cada movimiento de la cuenta (cargo, pago, reintegro o anulación). Los movimientos no se editan: una anulación referencia al movimiento que revierte. `origin` y `sourceId` indican qué servicio originó el cargo.

**Servicios**

- **SpaService / SpaReservation:** los servicios del spa y sus turnos. Un turno puede ser de un huésped alojado (ligado a su reserva) o de un cliente externo.
- **RestaurantReservation:** reserva de mesa de un huésped alojado.
- **RestaurantMenuItem / RoomServiceOrder:** la carta del restaurante y los pedidos de room service. El pedido guarda una copia de los ítems (nombre, precio, cantidad) para conservar el precio cobrado aunque la carta cambie.
- **SatisfactionSurvey:** la encuesta que se envía al huésped después del checkout (una por reserva).

**Conversación**

- **ChatSession / ChatMessage:** la conversación con cada huésped por Telegram. La sesión indica si la atiende el bot o un operador (`BOT`, `WAITING_HUMAN`, `HUMAN`) y qué operador la tomó.

**Personal y marketing**

- **User:** empleado o administrador del panel. Abre cuentas, atiende chats y crea campañas.
- **Campaign:** mensaje masivo enviado a un público de huéspedes.

## Decisiones de diseño

**El huésped no es una clase propia.** Se identifica por su `telegramUserId` y sus datos (nombre, DNI) se guardan en cada reserva, porque la misma persona puede reservar a nombre de otros o no tener reserva (cliente externo del spa, contacto de una campaña).

**Copias de datos para conservar el historial.** La reserva guarda el título y el porcentaje de la promoción aplicada y la política de cancelación vigente; el pedido de room service guarda los ítems con su precio. Así, editar una promoción, la política o la carta no cambia lo que ya se cobró.
