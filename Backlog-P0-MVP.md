# Backlog P0 MVP

Tickets FUT-01 a FUT-10. Entregan: invitar a un partido, capturar Voy / No voy / Tal vez y enviar el resumen al organizador. Índice en [[Backlog]].

## FUT-01 · Configurar app de Meta y número de prueba
**Épica:** Setup · **Depende de:** —

Como organizador, quiero una app de Meta con WhatsApp Cloud API activa para poder enviar y recibir mensajes del bot.

- Dado un portafolio de Meta Business, cuando creo la app y agrego WhatsApp, entonces obtengo `PHONE_NUMBER_ID`, `WABA_ID` y un token permanente de usuario del sistema.
- Dado el número de prueba, cuando registro mi celular y el de 2–3 amigos como destinatarios, entonces la plantilla `hello_world` les llega.
- Los secretos quedan solo en variables de entorno de Vercel, nunca en el repo.

## FUT-02 · Repo base: Next.js + Supabase + Vercel + carpeta specs
**Épica:** Setup · **Depende de:** —

Como desarrollador, quiero un esqueleto desplegable con CI para que cada spec llegue a producción sin fricción.

- Dado un push a `main`, cuando corre CI, entonces pasan lint, typecheck y tests, y Vercel despliega.
- Existe `specs/constitution.md` con las reglas del proyecto y una plantilla de spec.
- Hay un cliente de Supabase en el servidor y un cliente de WhatsApp tipado (`sendTemplate`, `sendText`).

## FUT-03 · Modelo de datos y migraciones
**Épica:** Datos · **Depende de:** FUT-02

Como desarrollador, quiero las tablas del modelo de datos versionadas para que el estado sea reproducible.

- Dadas las migraciones, cuando corro `supabase db reset`, entonces existen `players`, `matches`, `invitations` y `wa_events` con sus restricciones únicas.
- Insertar dos invitaciones para el mismo (partido, jugador) falla.
- Hay datos semilla con 3 jugadores y 1 partido para desarrollo.

## FUT-04 · Webhook: verificación, firma y log crudo
**Épica:** Webhook · **Depende de:** FUT-01, FUT-03

Como sistema, quiero recibir los eventos de Meta de forma segura para no procesar mensajes falsos ni duplicados.

- Dado un GET con `hub.verify_token` correcto, cuando Meta verifica, entonces respondo `hub.challenge` con 200; si el token es incorrecto, 403.
- Dado un POST con `X-Hub-Signature-256` inválida, entonces respondo 401 y no guardo nada.
- Dado un POST válido, entonces guardo el evento en `wa_events` y respondo 200 en menos de 2 s.
- Un mismo `wa_message_id` recibido dos veces se guarda una sola vez.

## FUT-05 · Plantilla de invitación con botones, aprobada
**Épica:** WhatsApp · **Depende de:** FUT-01

Como organizador, quiero una plantilla de utilidad aprobada para poder escribirle a cada jugador fuera de la ventana de 24 h.

- La plantilla `invitacion_partido` (es) tiene variables para nombre, día, hora y cancha, y 3 botones de respuesta rápida: Voy, No voy, Tal vez.
- Dado el envío a revisión, cuando Meta responde, entonces queda APPROVED en categoría Utility.
- Si Meta la reclasifica como Marketing, se ajusta el texto (sin tono promocional) y se reenvía.

## FUT-06 · Registro de jugadores
**Épica:** Jugadores · **Depende de:** FUT-03

Como organizador, quiero cargar a mis amigos con nombre y número para saber a quién invitar.

- Dado un número como `300 123 4567`, cuando lo guardo, entonces se normaliza a `+573001234567`.
- Un número repetido se rechaza con mensaje claro.
- Puedo marcar a un jugador como inactivo y deja de recibir invitaciones.
- Se registra `opted_in_at`: el jugador aceptó recibir mensajes del bot.

## FUT-07 · Crear partido
**Épica:** Partidos · **Depende de:** FUT-03

Como organizador, quiero crear un partido con fecha, hora, cancha y cupo para poder invitar a la gente.

- Dado un partido con fecha pasada, cuando lo guardo, entonces se rechaza.
- Un partido nuevo queda en estado `draft` hasta que envío invitaciones.
- La hora se guarda en UTC y se muestra en America/Bogota.

## FUT-08 · Enviar invitaciones a jugadores activos
**Épica:** WhatsApp · **Depende de:** FUT-05, FUT-06, FUT-07

Como organizador, quiero invitar a todos los jugadores activos con un solo comando para no escribirle a cada uno.

- Dado un partido en `draft` y 12 jugadores activos, cuando envío, entonces se crean 12 invitaciones `pending`, cada una con su `wa_message_id`, y el partido pasa a `open`.
- Reenviar no duplica: el jugador que ya tiene invitación no recibe otra.
- El payload de cada botón incluye `invitation_id` y la opción.
- Un envío fallido queda marcado y no detiene a los demás.

## FUT-09 · Registrar la respuesta del botón
**Épica:** Webhook · **Depende de:** FUT-04, FUT-08

Como jugador, quiero responder con un toque y recibir confirmación para saber que mi respuesta quedó.

- Dado un toque en Voy, cuando llega el webhook, entonces la invitación pasa a `yes`, guarda `responded_at` y el jugador recibe "Listo, quedaste anotado para el jueves 8 pm".
- Si el jugador escribe texto libre en vez de tocar un botón, recibe un recordatorio de usar los botones.
- Un evento ya procesado no vuelve a cambiar el estado.
- Una respuesta a un partido cerrado o cancelado recibe aviso y no cambia nada.

## FUT-10 · Resumen de asistencia al organizador
**Épica:** Resumen · **Depende de:** FUT-09

Como organizador, quiero ver quién va, quién no y quién falta para decidir si se juega.

- Dado un partido abierto, cuando escribo `ESTADO` al bot, entonces recibo conteo y nombres por grupo: Van, No van, Tal vez, Sin responder.
- Cada vez que alguien responde, el organizador recibe un aviso corto (configurable: activado por defecto).
- Solo el número del organizador puede pedir el resumen.

_Última revisión: 2026-11-08_
