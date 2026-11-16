# 📌 Resumen ejecutivo


# ⚖️ Qué decisiones tuvimos que tomar


# 🚀 Qué se agrega/modifica en esta iteración
### Para la entrega N°4 se implementan las siguientes funcionalidades:

## US-26: Cuenta corriente por reserva
### Descripción:
**Como** recepcionista del hotel, **quiero** que cada reserva tenga una cuenta corriente donde quede registrado cada consumo y cada pago, **para** saber en todo momento cuánto debe el huésped y por qué.


### Criterios de Aceptación:
* CA1: Cuando una reserva pasa a "Confirmada" se abre automáticamente su cuenta corriente, con saldo $0. Hay una sola cuenta por reserva. Las reservas pendientes, vencidas o canceladas no tienen cuenta.
* CA2: Cada movimiento registra el tipo (cargo, pago, anulación de cargo, anulación de pago o reintegro), el monto, una descripción, el origen (room service, spa, restó o recepción) con referencia al pedido o la reserva de servicio que lo generó, la fecha y hora y el usuario del panel que lo registró, o "Chamber" si lo registró el bot o el webhook.
* CA3: Los movimientos no se pueden editar ni eliminar. Para corregir un error se registra una anulación que referencia al movimiento original, y un movimiento no se puede anular dos veces.
* CA4: El saldo se calcula como la suma de cargos menos la suma de pagos, contando las anulaciones y los reintegros, y siempre coincide con los movimientos registrados.
* CA5: Los montos se guardan como decimales con dos posiciones, nunca con valores de punto flotante, y no se aceptan montos en cero ni negativos (el signo lo da el tipo de movimiento).
* CA6: Si dos usuarios registran movimientos sobre la misma cuenta al mismo tiempo, ambos quedan registrados y el saldo resulta correcto.
* CA7: Una cuenta cerrada por checkout no acepta movimientos nuevos.
* CA8: Las reservas que ya están confirmadas al momento del despliegue tienen su cuenta abierta mediante la migración.

## US-27: Cargos automáticos de room service, spa y restó
### Descripción:
**Como** huésped alojado, **quiero** que lo que consumo en room service, spa y restó se cargue a mi cuenta, **para** pagar todo junto al final de mi estadía sin tener que pagar cada consumo por separado.


### Criterios de Aceptación:
* CA1: Al confirmar un pedido de room service, Chamber le ofrece al huésped pagarlo ahora con el link de MercadoPago o cargarlo a la habitación. Lo mismo ocurre al confirmar una reserva de spa de un huésped alojado.
* CA2: En los dos casos el consumo genera un cargo en la cuenta de la reserva con el detalle (por ejemplo, "Room service: 2 café, 1 tostado" o "Spa: masaje descontracturante") y su monto, incluida la promoción aplicada si la hay. Si el huésped pagó con el link, cuando el webhook confirma el pago se registra también el pago en la cuenta.
* CA3: El cargo de room service se genera cuando el pedido pasa a "Recibido", y el de spa cuando la reserva pasa a "Confirmada". Un mismo pedido o reserva nunca genera más de un cargo, aunque cambie de estado varias veces o el evento se reciba repetido.
* CA4: Si un pedido de room service o una reserva de spa con cargo se cancela o se rechaza, se registra automáticamente la anulación del cargo. Si ya estaba pagado con el link, la devolución se maneja como hasta ahora y queda registrada en la cuenta.
* CA5: Desde el panel, en una reserva de mesa confirmada de un huésped alojado, el staff puede cargar el consumo del restó con el monto del ticket y, de forma opcional, el número de ticket o un detalle. Eso genera el cargo en la cuenta.
* CA6: Solo un usuario con rol Administrador puede anular un cargo del restó cargado por error, indicando un motivo obligatorio.
* CA7: No se generan cargos para clientes externos del spa ni para reservas sin cuenta abierta o con la cuenta ya cerrada. En esos casos se mantiene el pago en el momento.
* CA8: Los pedidos de room service y las reservas de spa existentes de reservas que siguen activas se reflejan en la cuenta mediante la migración: los pendientes de pago como cargo, y los pagados como cargo más pago.

## US-28: Registro de pagos en recepción
### Descripción:
**Como** recepcionista del hotel, **quiero** registrar los pagos que hace el huésped en efectivo, con tarjeta o por transferencia, incluso si paga en partes, **para** que su saldo quede actualizado y pueda hacer el checkout.

### Criterios de Aceptación:
* CA1: Desde la cuenta de una reserva el usuario puede registrar un pago indicando el monto, el medio de pago (efectivo, tarjeta de débito, tarjeta de crédito o transferencia) y una referencia opcional (por ejemplo, el número de operación o de cupón).
* CA2: Se pueden registrar varios pagos parciales con distintos medios hasta cancelar el saldo. Después de cada pago se muestra el saldo restante.
* CA3: No se puede registrar un pago mayor al saldo pendiente: el panel lo avisa y no lo registra.
* CA4: Antes de registrar el pago, el panel muestra un resumen (monto, medio y saldo resultante) y pide confirmación.
* CA5: Solo un usuario con rol Administrador puede anular un pago registrado por error, indicando un motivo obligatorio. La anulación queda registrada como un movimiento que referencia al pago original, y el saldo se recalcula.
* CA6: Si la cuenta tiene saldo a favor del huésped (por ejemplo, porque se anuló un cargo ya pagado), solo un usuario con rol Administrador puede registrar el reintegro, con medio y motivo, hasta dejar el saldo en $0.
* CA7: Pueden registrar pagos los usuarios autenticados del panel con rol Administrador o Empleado.

## US-29: Cobro del saldo por MercadoPago
### Descripción:
**Como** huésped alojado, **quiero** recibir un link de MercadoPago para pagar el saldo de mi cuenta, **para** cancelar mis consumos desde el celular sin pasar por recepción.

### Criterios de Aceptación:
* CA1: El huésped puede pedirle a Chamber el saldo de su cuenta y un link para pagarlo. Desde el panel, el usuario también puede generar el link y enviárselo al huésped por Chamber.
* CA2: El link se genera por el saldo pendiente en ese momento, muestra el detalle de la cuenta y vence a las 24 horas (o en el checkout, lo que ocurra primero). Si el saldo es $0, Chamber lo informa y no genera un link.
* CA3: Cuando el webhook de MercadoPago confirma el pago, se registra automáticamente en la cuenta con medio "MercadoPago" y la referencia del pago, y Chamber le avisa al huésped que se acreditó y cuál es su saldo actual.
* CA4: Un mismo pago de MercadoPago nunca se registra dos veces, aunque el webhook llegue repetido. Se valida la firma del webhook igual que en los pagos de reservas.
* CA5: Si el saldo cambió después de generar el link (por ejemplo, el huésped consumió algo más), el pago se registra igual y la cuenta muestra el nuevo saldo pendiente. Si el pago deja saldo a favor, se resuelve con un reintegro (US-28 CA6).
* CA6: Si el pago es rechazado o queda pendiente, no se registra en la cuenta y Chamber le informa al huésped el estado.
* CA7: Chamber solo informa el saldo y envía el link a huéspedes actualmente alojados, y sobre su propia reserva.

## US-30: Checkout con cuenta saldada
### Descripción:
**Como** recepcionista del hotel, **quiero** hacer el checkout del huésped solo cuando su cuenta corriente está saldada, **para** que ninguna estadía termine con consumos sin cobrar.

### Criterios de Aceptación:
* CA1: Desde el panel, el usuario puede iniciar el checkout de una reserva confirmada de un huésped alojado. Antes de confirmarlo ve el estado de cuenta con todos los movimientos y el saldo.
* CA2: Si el saldo no es $0, el checkout no se puede completar: el panel muestra el monto pendiente y ofrece registrar un pago o generar el link de MercadoPago.
* CA3: Si hay pedidos de room service o reservas de spa todavía en curso (sin entregar ni cancelar), el panel lo avisa antes de confirmar el checkout.
* CA4: Al completar el checkout se registran la fecha y hora y el usuario que lo hizo, la cuenta queda cerrada y la estadía pasa a figurar como finalizada.
* CA5: Una vez hecho el checkout, Chamber deja de ofrecerle al huésped room service y cargos a la habitación, y los links de pago pendientes de esa cuenta dejan de ser válidos.
* CA6: Pueden hacer el checkout los usuarios autenticados del panel con rol Administrador o Empleado.

## US-31: Estado de cuenta y recibos en PDF
### Descripción:
**Como** huésped, **quiero** recibir el estado de cuenta de mi estadía y los recibos de mis pagos en PDF, **para** tener el detalle de lo que consumí y pagué.

### Criterios de Aceptación:
* CA1: Desde la cuenta de una reserva, el usuario puede previsualizar y descargar el estado de cuenta en PDF, con los datos del huésped y la reserva (habitación y fechas), cada movimiento (fecha, detalle, origen y monto), el total de cargos, el total de pagos y el saldo.
* CA2: Por cada pago se puede descargar un recibo en PDF con el número de recibo, la fecha, el monto, el medio de pago, la referencia y el saldo restante después de ese pago.
* CA3: Los movimientos anulados aparecen junto con su anulación, para que el estado de cuenta coincida con el saldo.
* CA4: Al completar el checkout, Chamber le envía al huésped por Telegram el estado de cuenta final en PDF. Si el envío falla, queda registrado sin afectar el checkout.
* CA5: Los PDF indican claramente que son comprobantes internos y no válidos como factura, y mantienen el diseño de los PDF del hotel (logo, colores y tipografía, como en US-25).

## US-32: Gestión de la cuenta corriente desde el panel
### Descripción:
**Como** recepcionista del hotel, **quiero** ver y operar la cuenta corriente de cada reserva desde el panel, **para** consultar los consumos, cobrar y hacer el checkout desde un solo lugar.

### Criterios de Aceptación:
* CA1: Desde el detalle de una reserva confirmada se accede a su cuenta corriente, que muestra el saldo destacado, el total de cargos, el total de pagos y el estado de la cuenta (abierta o cerrada).
* CA2: La cuenta muestra el listado de movimientos ordenado por fecha, con tipo, detalle, origen, monto, usuario que lo registró y, si corresponde, si fue anulado. Se puede filtrar por tipo de movimiento y por origen.
* CA3: Desde la cuenta el usuario puede registrar un pago (US-28), generar y enviar el link de MercadoPago (US-29), descargar el estado de cuenta y los recibos (US-31) e iniciar el checkout (US-30).
* CA4: En la reserva de mesa del restó, el staff puede cargar el consumo del ticket (US-27 CA5).
* CA5: Las acciones de anular un cargo o un pago y registrar un reintegro solo se muestran a usuarios con rol Administrador, y piden un motivo y una confirmación en pantalla.
* CA6: Los cambios de saldo se reflejan sin recargar la página después de cada acción, y un pago registrado por el webhook se ve al volver a abrir la cuenta.
* CA7: El listado de reservas permite identificar qué reservas tienen saldo pendiente y su monto.
* CA8: Los montos se muestran con formato de pesos (por ejemplo, $12.500,00) y los errores (pago mayor al saldo, cuenta cerrada, checkout con saldo pendiente) se muestran con un mensaje claro.