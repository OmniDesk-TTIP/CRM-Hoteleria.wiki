# 📌 Resumen ejecutivo

En la cuarta entrega el objetivo fue que OmniDesk acompañe al huésped **hasta el final de su estadía**: hasta ahora el sistema cubría la reserva y los servicios, pero lo que el huésped consumía durante la estadía se pagaba por separado y no quedaba registrado en un solo lugar. Para eso se incorporó la **cuenta corriente de la estadía**, con foco en tres ejes:

- **Saber en todo momento cuánto debe el huésped y por qué:** cada reserva confirmada tiene una cuenta donde queda registrado cada consumo, cada pago y cada corrección, con quién lo registró y cuándo, y el saldo se ve al instante desde el panel (US-26).
- **Consumir sin pagar cada cosa por separado:** al pedir room service, Chamber le ofrece al huésped pagarlo con el link o cargarlo a la habitación, y el staff carga a la cuenta los consumos del restó, del bar y los extras de recepción. Recepción registra los pagos, incluso en partes y con distintos medios (US-27).
- **Cerrar la estadía sin consumos sin cobrar:** el checkout solo se completa con la cuenta saldada, cierra la cuenta y deja de habilitar al huésped como alojado, y el hotel puede entregarle el estado de cuenta en PDF con todo lo que consumió y pagó (US-28).

# ⚖️ Qué decisiones tuvimos que tomar

* **La cuenta se abre al cobrar el resto de la estadía:** en lugar de abrirse al confirmar la reserva, la cuenta se abre cuando recepción registra el pago del resto de la estadía (total menos la seña). Así la cuenta solo junta los consumos y no mezcla el pago del alojamiento, que ya tenía su propio flujo con la seña. Lo que el huésped consumió antes de abrirla (por ejemplo, un room service) entra a la cuenta en el momento de la apertura.
* **Movimientos que no se editan ni se borran:** la cuenta funciona como un libro contable. Un error no se corrige modificando el movimiento, sino registrando una anulación que lo referencia, y un movimiento no se puede anular dos veces. De esta forma siempre queda el historial de qué se corrigió, quién lo hizo y por qué.
* **El saldo se calcula, no se guarda:** el saldo sale siempre de sumar los movimientos, y las sumas se hacen en centavos enteros para evitar errores de redondeo. Así el saldo nunca puede quedar desincronizado con el detalle que ve el huésped en el estado de cuenta.
* **Sin cargos ni pagos duplicados:** cada movimiento automático tiene una clave única, así que si el evento de un pedido llega repetido o el pedido cambia varias veces de estado, la cuenta no registra el consumo dos veces. Lo mismo pasa con un doble clic al registrar un pago. Además, si hay un problema al actualizar la cuenta, el pedido del huésped sigue adelante igual y la cuenta se completa con el próximo evento.
* **Room service: pagar ahora o cargar a la habitación:** Chamber solo ofrece "Cargar a la habitación" si la reserva tiene la cuenta abierta. Todo pedido confirmado genera su cargo en la cuenta, y si el huésped lo paga con el link, el pago se registra automáticamente cuando Mercado Pago lo confirma. Si el pedido se cancela, el cargo se anula solo.
* **Restó y bar cargados a mano con el ticket:** en lugar de integrarnos con el sistema de caja del restó y del bar, el staff carga el consumo en la cuenta con el número de ticket y el monto. Recepción también puede cargar extras (por ejemplo, lavandería) indicando qué se cobra. Por la misma razón, el cobro con tarjeta lo hace el posnet del hotel y el sistema solo lo registra.
* **Las correcciones de plata son solo del administrador:** los empleados pueden cargar consumos, cobrar y hacer el checkout, pero anular un cargo manual o un pago y registrar un reintegro queda reservado al rol Administrador y siempre pide un motivo. Además, un pago no puede superar el saldo pendiente y un reintegro no puede superar el saldo a favor del huésped.
* **Checkout con la cuenta en $0, pero sin trabar la operación:** el checkout no se puede completar si el huésped debe plata o si tiene saldo a favor (en ese caso primero se hace el reintegro). En cambio, si quedan pedidos de room service o turnos de spa en curso, el panel los avisa pero deja confirmar el checkout igual: es una decisión de recepción, porque después del checkout esos consumos ya no se pueden cargar ni anular en la cuenta.
* **Después del checkout no entra nada más:** la cuenta queda cerrada, vencen los links de pago de room service que quedaron sin pagar y el huésped deja de figurar como alojado aunque su fecha de salida no haya pasado. Si igual llega un pago con la cuenta cerrada, no se registra y queda avisado para devolverlo desde recepción.
* **Estado de cuenta como comprobante interno:** el PDF muestra cada movimiento junto con su anulación, si la tiene, para que coincida con el saldo, y aclara que no es válido como factura, ya que la facturación queda fuera del alcance del sistema.
* **Alcance acotado a room service y consumos manuales:** el spa sigue cobrándose en el momento con su link de pago, y el saldo se cobra en recepción. Cargar el spa a la habitación y enviarle al huésped un link para pagar el saldo por Chamber quedaron para una próxima iteración.

# 🚀 Qué se agrega/modifica en esta iteración
### Para la entrega N°4 se implementan las siguientes funcionalidades:

## US-26: Cuenta corriente de la estadía
### Descripción:
**Como** recepcionista del hotel, **quiero** que cada estadía tenga una cuenta corriente donde quede registrado cada consumo y cada pago, **para** saber en todo momento cuánto debe el huésped y por qué.

### Criterios de Aceptación:
* CA1: Desde el listado de reservas se accede a la cuenta de cada reserva confirmada. Si todavía no tiene cuenta, recepción registra el pago del resto de la estadía (total menos la seña, con su medio de pago) y con eso se abre la cuenta. Hay una sola cuenta por reserva y solo las reservas confirmadas pueden tenerla.
* CA2: Al abrir la cuenta entran los consumos que el huésped ya hizo durante la estadía (por ejemplo, pedidos de room service).
* CA3: Cada movimiento registra el tipo (cargo, pago, anulación de cargo, anulación de pago o reintegro), el monto, una descripción, el origen (room service, restó, bar o recepción), la fecha y hora y quién lo registró: el usuario del panel o "Chamber" si fue automático.
* CA4: Los movimientos no se editan ni se eliminan. Un error se corrige con una anulación que referencia al movimiento original, y un movimiento no se puede anular dos veces.
* CA5: El saldo no se guarda: se calcula siempre a partir de los movimientos (cargos menos pagos, contando anulaciones y reintegros), en centavos para evitar errores de redondeo. No se aceptan montos en cero, negativos ni con más de dos decimales.
* CA6: La cuenta muestra el saldo destacado, el total de cargos, el total de pagos, su estado (abierta o cerrada) y el listado de movimientos con tipo, detalle, origen, monto, quién lo registró y si fue anulado.
* CA7: Los registros repetidos (un doble clic o un evento que llega dos veces) no duplican movimientos, y si dos usuarios operan sobre la misma cuenta al mismo tiempo el saldo resulta correcto.
* CA8: Pueden ver y operar la cuenta los usuarios del panel con rol Administrador o Empleado.

## US-27: Consumos y pagos de la estadía
### Descripción:
**Como** huésped alojado, **quiero** cargar mis consumos a la habitación y pagarlos todos juntos, **para** no tener que pagar cada consumo por separado; **y como** recepcionista, **quiero** registrar esos consumos y los pagos del huésped, **para** que el saldo esté siempre al día.

### Criterios de Aceptación:
* CA1: Al confirmar un pedido de room service, Chamber le ofrece al huésped pagarlo ahora con el link de Mercado Pago o cargarlo a la habitación. "Cargar a la habitación" solo se ofrece si la reserva tiene la cuenta abierta.
* CA2: Todo pedido de room service confirmado genera un cargo en la cuenta con su detalle (por ejemplo, "Room service: 2 x Café, 1 x Tostado") y su monto. Si el huésped lo paga con el link, cuando Mercado Pago confirma el pago se registra también el pago, con la referencia de la operación.
* CA3: Si el pedido se cancela, su cargo se anula automáticamente. Un mismo pedido nunca genera más de un cargo ni más de un pago, aunque cambie de estado varias veces o el evento se repita.
* CA4: Desde la cuenta, el staff carga los consumos del restó y del bar (con el número de ticket y un detalle opcional) y los extras de recepción (con el detalle obligatorio de qué se cobra). Solo un Administrador puede anular uno de estos cargos, indicando el motivo.
* CA5: Recepción registra pagos totales o parciales indicando el monto, el medio (efectivo, tarjeta, transferencia o Mercado Pago) y una referencia opcional. Un pago no puede superar el saldo pendiente, y después de cada pago se ve el saldo restante.
* CA6: Solo un Administrador puede anular un pago registrado por error, con un motivo, o registrar el reintegro de un saldo a favor del huésped, sin superar ese saldo.
* CA7: Una cuenta cerrada no acepta movimientos nuevos. Si después del cierre llega el pago de un link, no se registra y queda avisado en el log para devolverlo desde recepción.

## US-28: Checkout y estado de cuenta
### Descripción:
**Como** recepcionista del hotel, **quiero** hacer el checkout solo cuando la cuenta del huésped está saldada y entregarle el estado de cuenta, **para** que ninguna estadía termine con consumos sin cobrar y el huésped tenga el detalle de lo que consumió y pagó.

### Criterios de Aceptación:
* CA1: Desde la cuenta de una reserva confirmada, el usuario inicia el checkout. No se puede hacer si la reserva no tiene la cuenta abierta o si ya tiene el checkout hecho.
* CA2: Si el saldo no es $0, el checkout no se completa: el panel muestra el monto pendiente o, si el huésped tiene saldo a favor, pide hacer el reintegro antes.
* CA3: Si hay pedidos de room service o turnos de spa todavía en curso, el panel los lista y avisa que después del checkout ya no se van a poder cargar ni anular en la cuenta. Recepción puede confirmar el checkout igual.
* CA4: Al completar el checkout se registran la fecha, la hora y el usuario que lo hizo, y la cuenta queda cerrada.
* CA5: Después del checkout el huésped deja de figurar como alojado, aunque la fecha de salida no haya pasado: Chamber ya no le ofrece room service y vencen los links de pago de room service que quedaron sin pagar.
* CA6: Desde la cuenta se puede ver y descargar el estado de cuenta en PDF, con los datos del huésped y la reserva (habitación y fechas), la fecha del checkout, cada movimiento (fecha, detalle, origen y monto), el total de cargos, el total de pagos y el saldo. Cada movimiento anulado aparece seguido de su anulación.
* CA7: El PDF indica que es un comprobante interno, no válido como factura, y mantiene el diseño de los PDF del hotel (como en US-25).
* CA8: Pueden hacer el checkout y descargar el estado de cuenta los usuarios del panel con rol Administrador o Empleado.
