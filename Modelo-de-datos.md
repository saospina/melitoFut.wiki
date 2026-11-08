# Modelo de datos

Cinco tablas en Postgres (Supabase). Las migraciones están versionadas y `supabase db reset` debe reconstruir todo (FUT-03).

```mermaid
erDiagram
  players ||--o{ invitations : recibe
  matches ||--o{ invitations : tiene
```

`wa_events` se relaciona con `invitations` por `wa_message_id` (sin llave foránea). `recurring_rules` genera partidos desde FUT-14 (P1).

## Tablas

| Tabla | Campos clave | Notas |
|---|---|---|
| `players` | id, name, phone_e164, role (jugador/arquero), active, opted_in_at | `phone_e164` único |
| `matches` | id, starts_at, venue, capacity, status (draft/open/closed/cancelled), rsvp_deadline | Hora en UTC, se muestra en America/Bogota |
| `invitations` | id, match_id, player_id, wa_message_id, status (pending/yes/no/maybe/waitlist), responded_at, reminders_sent | Único `(match_id, player_id)` |
| `wa_events` | id, wa_message_id, type, payload jsonb, received_at, processed_at | Log crudo del webhook; base de la idempotencia |
| `recurring_rules` | id, weekday, time, venue, capacity, send_offset_hours, active | P1 (FUT-14) |

Los tipos exactos de columna se deciden en la spec de FUT-03.

## Reglas que el modelo debe hacer cumplir

- **Teléfonos en E.164**: `300 123 4567` se normaliza a `+573001234567`. Un número repetido se rechaza.
- **Una invitación por jugador y partido**: insertar dos para el mismo par falla.
- **Fechas en UTC** en base de datos, mostradas en America/Bogota. No se aceptan partidos con fecha pasada.
- **Consentimiento**: `opted_in_at` registra que el jugador aceptó recibir mensajes del bot. Sin eso no se le escribe.
- **Idempotencia**: un mismo `wa_message_id` se guarda una sola vez en `wa_events` y un evento ya procesado no vuelve a cambiar el estado.
- **Jugadores inactivos** no reciben invitaciones.
- **RLS activo**; la service role solo se usa en el servidor.

## Payload de los botones

Cada botón de la plantilla lleva `invitation_id` y la opción elegida. Así el webhook no tiene que adivinar a qué partido responde el jugador.

## Datos semilla para desarrollo

3 jugadores y 1 partido.

Estados y transiciones: [[Ciclo de un partido]].

_Última revisión: 2026-11-08_
