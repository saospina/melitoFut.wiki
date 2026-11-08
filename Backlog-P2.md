# Backlog P2

Tickets FUT-17 a FUT-21: pulir y operar. Índice en [[Backlog]].

## FUT-17 · Cancelar partido y avisar
**Épica:** Partidos · **Depende de:** FUT-08

Como organizador, quiero cancelar un partido por lluvia y que todos se enteren con un solo paso.

- Dado un partido abierto, cuando lo cancelo, entonces todos los que respondieron Voy o Tal vez reciben aviso y el partido pasa a `cancelled`.
- Se puede indicar un motivo opcional.

## FUT-18 · Baja voluntaria del jugador
**Épica:** Jugadores · **Depende de:** FUT-09

Como jugador, quiero dejar de recibir invitaciones escribiendo BAJA.

- Dado un jugador que escribe `BAJA`, entonces queda inactivo, recibe confirmación y no recibe más invitaciones.
- `ALTA` lo reactiva.

## FUT-19 · Estadísticas de asistencia
**Épica:** Panel · **Depende de:** FUT-16

Como organizador, quiero ver quién viene más y quién cancela tarde para priorizar a los fijos.

- El panel muestra por jugador: invitaciones, asistencias, bajas tardías y tasa de respuesta en los últimos 3 meses.

## FUT-20 · Monitoreo de errores y costos
**Épica:** Operación · **Depende de:** FUT-08

Como organizador, quiero enterarme si los mensajes fallan o el costo sube.

- Los webhooks de estado (`sent`, `delivered`, `read`, `failed`) se guardan por invitación.
- Si más del 20 % de un envío falla, recibo una alerta.
- Un resumen mensual muestra plantillas enviadas y costo estimado.

## FUT-21 · Pasar al número de producción
**Épica:** Operación · **Depende de:** FUT-10

Como organizador, quiero un número definitivo para invitar a todo el grupo, no solo a los destinatarios de prueba.

- El número queda registrado y verificado, con nombre visible aprobado y método de pago en la cuenta de WhatsApp Business.
- La plantilla aprobada funciona desde el número nuevo y todos los jugadores la reciben.

_Última revisión: 2026-11-08_
