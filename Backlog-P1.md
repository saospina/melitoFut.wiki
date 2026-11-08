# Backlog P1

Tickets FUT-11 a FUT-16: automatizar y ordenar. Índice en [[Backlog]].

## FUT-11 · Recordatorio automático a pendientes
**Épica:** Automatización · **Depende de:** FUT-09

Como organizador, quiero que el bot persiga a los que no responden para dejar de hacerlo yo.

- Dada una invitación `pending` 24 h después del envío, cuando corre el cron, entonces el jugador recibe un recordatorio y `reminders_sent` sube a 1.
- Máximo 2 recordatorios por invitación; ninguno después de `rsvp_deadline`.
- No se envían recordatorios entre 9 pm y 7 am hora Colombia.

## FUT-12 · Cupo máximo y lista de espera
**Épica:** Partidos · **Depende de:** FUT-09

Como organizador, quiero un cupo por partido para no pasarme de jugadores.

- Dado un partido con cupo 14 y 14 confirmados, cuando el jugador 15 toca Voy, entonces queda en `waitlist` y recibe su posición.
- El resumen muestra la lista de espera en orden de llegada.

## FUT-13 · Cambio de respuesta y liberación de cupo
**Épica:** Partidos · **Depende de:** FUT-12

Como jugador, quiero cambiar mi respuesta si me sale algo para no dejar al equipo colgado.

- Dado un jugador confirmado, cuando toca No voy, entonces su cupo se libera y el primero en espera pasa a `yes` y recibe aviso.
- El organizador recibe aviso de bajas a menos de 6 h del partido.

## FUT-14 · Partidos recurrentes con envío programado
**Épica:** Automatización · **Depende de:** FUT-07, FUT-08

Como organizador, quiero definir "martes y jueves 8 pm en la cancha X" una vez para que las invitaciones salgan solas.

- Dada una regla recurrente activa, cuando llega la hora de envío (p. ej. 48 h antes), entonces se crea el partido y se envían las invitaciones sin intervención.
- Puedo pausar una regla sin borrarla.
- Correr el cron dos veces no crea dos partidos para la misma fecha.

## FUT-15 · Comandos del organizador por WhatsApp
**Épica:** Resumen · **Depende de:** FUT-10

Como organizador, quiero manejar lo básico desde el chat del bot para no abrir un panel.

- `ESTADO`, `RECORDAR`, `CERRAR` y `AYUDA` funcionan solo desde el número del organizador.
- Un comando desconocido responde con la lista de comandos.

## FUT-16 · Panel web del organizador
**Épica:** Panel · **Depende de:** FUT-10

Como organizador, quiero una página con jugadores, partidos y respuestas para ver todo de un vistazo.

- El panel está protegido por login (Supabase Auth, solo mi correo).
- Puedo crear partidos, editar jugadores y ver respuestas en tiempo real.
- Funciona bien en el celular.

_Última revisión: 2026-11-08_
