# Visión y alcance

## El problema

Anthony organiza partidos de fútbol amateur con un grupo de amigos. Para saber quién juega, los contacta **uno a uno por WhatsApp**, varias veces por semana. No existe un grupo de WhatsApp para esto y el grupo **no quiere tener uno**.

## La solución

Un bot de WhatsApp (API oficial, Cloud API) que:

1. Invita a cada jugador por privado: "¿Vienes al partido del jueves 8 pm?" con botones **Voy / No voy / Tal vez**.
2. Registra la respuesta con un solo toque.
3. Le entrega al organizador el resumen: quién va, quién no, quién falta.

Con eso el MVP ya elimina el contacto uno a uno.

## Principios

- **Sin grupo de WhatsApp.**
- **Sin app nueva** que instalar.
- **Una respuesta = un toque.**
- **Costo de centavos** al mes (ver [[Análisis y alternativas]]).
- **La spec manda sobre el código** (ver [[Desarrollo con SDD]]).

## Usuarios

| Rol | Quién | Qué necesita |
|---|---|---|
| Organizador | Anthony, único administrador | Invitar, ver la lista, recordar a los pendientes, cancelar |
| Jugador | 10–25 amigos | Responder rápido desde WhatsApp y saber que su respuesta quedó |

## Alcance por fases

| Fase | Tickets | Qué entrega |
|---|---|---|
| **MVP (P0)** | FUT-01 a FUT-10 | Invitar a un partido, capturar Voy / No voy / Tal vez y enviar el resumen al organizador |
| **P1** | FUT-11 a FUT-16 | Recordatorios automáticos, cupo y lista de espera, cambio de respuesta, partidos recurrentes, comandos por WhatsApp y panel web |
| **P2** | FUT-17 a FUT-21 | Cancelar y avisar, baja voluntaria, estadísticas, monitoreo de errores y costos, número de producción |

Detalle de cada ticket en [[Backlog]]. Fechas en [[Roadmap]].

## Supuestos

- 10–25 jugadores y 1–3 partidos por semana.
- Un solo organizador.
- Número de WhatsApp dedicado al bot. Se arranca con el **número de prueba de Meta**.
- Stack: Next.js (route handlers) en Vercel + Supabase (Postgres + cron).
- Costo esperado: centavos de dólar al mes en plantillas de utilidad para números de Colombia.

## Fuera de alcance

- Pagos de la cancha.
- Grupos de WhatsApp.
- IA conversacional.

## Piloto

El número de prueba solo llega a unos pocos destinatarios registrados. El MVP se pilotea con 3–5 amigos; FUT-21 abre el bot a todo el grupo.

_Última revisión: 2026-11-08_
