# Arquitectura

Todo vive en dos piezas: **Next.js en Vercel** (webhook, envío, cron y panel) y **Supabase** (datos, auth y cron). Meta solo transporta mensajes.

## Diagrama de componentes

```mermaid
flowchart LR
  ORG["Organizador"]
  PL["Jugadores (WhatsApp)"]
  META["Meta WhatsApp Cloud API"]

  subgraph VERCEL["Vercel - Next.js"]
    PANEL["Panel admin (FUT-16)"]
    ACT["Server Actions: partidos y jugadores"]
    DOM["Dominio: cupo y estados"]
    ENV["Envio de invitaciones (plantillas)"]
    WH["Webhook /api/wa: firma + botones"]
    CRON["Cron /api/cron: recordatorios y recurrentes"]
  end

  subgraph SUPA["Supabase"]
    DB[("Postgres: players, matches, invitations, wa_events, recurring_rules")]
    AUTH["Auth: login del organizador"]
    PGC["pg_cron"]
  end

  ORG -->|gestiona partidos| PANEL
  ORG -.->|comandos por WhatsApp| META
  PANEL --> ACT
  PANEL -.-> AUTH
  ACT --> DOM
  CRON --> DOM
  DOM --> ENV
  ENV -->|envia plantilla| META
  META -->|invitacion con botones| PL
  PL -->|Voy / No voy / Tal vez| META
  META -->|webhook| WH
  WH --> DOM
  DOM -->|supabase-js, service role| DB
  PGC -->|dispara| CRON
```

## Qué hace cada pieza

| Pieza | Responsabilidad | Tickets |
|---|---|---|
| **Panel admin** | Crear partidos, editar jugadores, ver respuestas en tiempo real. Login con Supabase Auth | FUT-16, FUT-19 |
| **Server Actions** | Operaciones del organizador: partidos y jugadores | FUT-06, FUT-07 |
| **Dominio** | Reglas de negocio: cupo, lista de espera, estados de partido e invitación | FUT-09, FUT-12, FUT-13 |
| **Envío de invitaciones** | Crea las invitaciones y manda la plantilla con botones; un envío fallido no detiene a los demás | FUT-05, FUT-08 |
| **Webhook `/api/wa`** | Verifica token y firma, guarda el evento crudo y registra la respuesta | FUT-04, FUT-09 |
| **Cron `/api/cron`** | Recordatorios a pendientes y creación de partidos recurrentes | FUT-11, FUT-14 |
| **Postgres** | Fuente de verdad: jugadores, partidos, invitaciones, eventos | FUT-03 |
| **Auth** | Login del organizador (solo su correo) | FUT-16 |
| **pg_cron** | Dispara las tareas programadas | FUT-11, FUT-14 |

## Notas de diseño

- Todo acceso a datos desde Vercel usa `supabase-js` con la **service role**, **solo en el servidor**. RLS activo en las tablas.
- El organizador también puede manejar lo básico desde el chat del bot (FUT-15): `ESTADO`, `RECORDAR`, `CERRAR`, `AYUDA`.
- El webhook **guarda primero y procesa después**: responde 200 en menos de 2 s y es idempotente por `wa_message_id`.
- Los jugadores nunca ven un panel ni una app: todo pasa en su chat de WhatsApp.

Ver también: [[Infraestructura]] · [[Ciclo de un partido]] · [[Modelo de datos]]

_Última revisión: 2026-11-08_
