# Ciclo de un partido

Cómo viaja un partido desde que el organizador lo crea hasta que se juega.

## Secuencia principal

```mermaid
sequenceDiagram
  autonumber
  actor Org as Organizador
  participant App as App (Vercel)
  participant DB as Supabase
  participant WA as WhatsApp API
  actor Jug as Jugador

  rect rgb(219, 228, 255)
  Note over Org,Jug: Invitar (FUT-07, FUT-08)
  Org->>App: crea partido
  App->>DB: guarda partido e invitaciones
  App->>WA: plantilla con botones
  WA->>Jug: mensaje Voy / No voy / Tal vez
  end

  rect rgb(211, 249, 216)
  Note over Org,Jug: Responder (FUT-04, FUT-09)
  Jug->>WA: toca Voy
  WA->>App: webhook firmado
  App->>DB: registra respuesta
  App-->>WA: confirmacion
  WA-->>Jug: Listo, quedaste anotado
  end

  rect rgb(229, 219, 255)
  Note over Org,Jug: Recordar y cerrar (FUT-10, FUT-11)
  DB->>App: pg_cron llama /api/cron
  App->>WA: recordatorio a pendientes
  WA->>Jug: recordatorio
  App-->>Org: resumen de asistencia
  end
```

## Estados de un partido

```mermaid
stateDiagram-v2
  [*] --> draft: crear partido (FUT-07)
  draft --> open: enviar invitaciones (FUT-08)
  open --> closed: cierre de respuestas
  open --> cancelled: cancelar (FUT-17)
  closed --> [*]
  cancelled --> [*]
```

| Estado | Significado |
|---|---|
| `draft` | Creado, todavía sin invitaciones enviadas |
| `open` | Invitaciones enviadas; se aceptan respuestas |
| `closed` | Respuestas cerradas (por `CERRAR` o por `rsvp_deadline`) |
| `cancelled` | Cancelado; los que dijeron Voy o Tal vez reciben aviso |

La pregunta de cuántas horas antes del partido se cierran las respuestas sigue abierta (ver [[Riesgos y preguntas abiertas]]).

## Estados de una invitación

```mermaid
stateDiagram-v2
  [*] --> pending: invitación enviada
  pending --> yes: toca Voy
  pending --> no: toca No voy
  pending --> maybe: toca Tal vez
  pending --> waitlist: Voy con cupo lleno (FUT-12)
  yes --> no: cambia de respuesta (FUT-13)
  waitlist --> yes: se libera un cupo (FUT-13)
```

Un jugador puede cambiar su respuesta mientras el partido esté abierto (FUT-13).

## Variantes del flujo

| Situación | Qué pasa | Ticket |
|---|---|---|
| El jugador toca **No voy** o **Tal vez** | Mismo flujo, otro estado de invitación | FUT-09 |
| **Cupo lleno** | El jugador queda en `waitlist` y recibe su posición | FUT-12 |
| Alguien se baja | Su cupo se libera y el primero en espera pasa a `yes` con aviso | FUT-13 |
| Baja a menos de 6 h del partido | El organizador recibe aviso | FUT-13 |
| El jugador **escribe texto libre** | Recibe un recordatorio de usar los botones | FUT-09 |
| Respuesta a partido **cerrado o cancelado** | Recibe aviso y no cambia nada | FUT-09, FUT-17 |
| El mismo evento llega **dos veces** | Se procesa una sola vez | FUT-04, FUT-09 |
| **Envío fallido** | Se marca la invitación y no detiene a las demás; el monitoreo llega después | FUT-08, FUT-20 |
| Pendiente sin responder 24 h | Recordatorio automático (máximo 2, ninguno después de `rsvp_deadline`, ninguno entre 9 pm y 7 am) | FUT-11 |
| Regla recurrente activa | El cron crea el partido y envía las invitaciones solo | FUT-14 |
| **Lluvia** | El organizador cancela y todos se enteran en un paso | FUT-17 |
| El jugador escribe `BAJA` | Queda inactivo y no recibe más invitaciones; `ALTA` lo reactiva | FUT-18 |

Ver también: [[Modelo de datos]] · [[WhatsApp Cloud API]]

_Última revisión: 2026-11-08_
