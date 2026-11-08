# Backlog

21 tickets (FUT-01 a FUT-21) en orden de desarrollo. Los 10 primeros (P0) son el MVP.

> **Fuente viva:** el [tablero del GitHub Project](https://github.com/users/saospina/projects/5/views/1). Esta página es el mapa; si difiere del tablero, manda el tablero. Los criterios completos están en [[Backlog P0 MVP]], [[Backlog P1]] y [[Backlog P2]].

## Resumen en orden de desarrollo

| Orden | Ticket | Título | Épica | Prioridad | Depende de |
|---|---|---|---|---|---|
| 1 | FUT-01 | Configurar app de Meta y número de prueba | Setup | P0 | — |
| 2 | FUT-02 | Repo base: Next.js + Supabase + Vercel + carpeta specs | Setup | P0 | — |
| 3 | FUT-03 | Modelo de datos y migraciones | Datos | P0 | FUT-02 |
| 4 | FUT-04 | Webhook: verificación, firma y log crudo | Webhook | P0 | FUT-01, FUT-03 |
| 5 | FUT-05 | Plantilla de invitación con botones, aprobada | WhatsApp | P0 | FUT-01 |
| 6 | FUT-06 | Registro de jugadores | Jugadores | P0 | FUT-03 |
| 7 | FUT-07 | Crear partido | Partidos | P0 | FUT-03 |
| 8 | FUT-08 | Enviar invitaciones a jugadores activos | WhatsApp | P0 | FUT-05, FUT-06, FUT-07 |
| 9 | FUT-09 | Registrar la respuesta del botón | Webhook | P0 | FUT-04, FUT-08 |
| 10 | FUT-10 | Resumen de asistencia al organizador | Resumen | P0 | FUT-09 |
| 11 | FUT-11 | Recordatorio automático a pendientes | Automatización | P1 | FUT-09 |
| 12 | FUT-12 | Cupo máximo y lista de espera | Partidos | P1 | FUT-09 |
| 13 | FUT-13 | Cambio de respuesta y liberación de cupo | Partidos | P1 | FUT-12 |
| 14 | FUT-14 | Partidos recurrentes con envío programado | Automatización | P1 | FUT-07, FUT-08 |
| 15 | FUT-15 | Comandos del organizador por WhatsApp | Resumen | P1 | FUT-10 |
| 16 | FUT-16 | Panel web del organizador | Panel | P1 | FUT-10 |
| 17 | FUT-17 | Cancelar partido y avisar | Partidos | P2 | FUT-08 |
| 18 | FUT-18 | Baja voluntaria del jugador | Jugadores | P2 | FUT-09 |
| 19 | FUT-19 | Estadísticas de asistencia | Panel | P2 | FUT-16 |
| 20 | FUT-20 | Monitoreo de errores y costos | Operación | P2 | FUT-08 |
| 21 | FUT-21 | Pasar al número de producción | Operación | P2 | FUT-10 |

## Por épica

| Épica | Tickets |
|---|---|
| Setup | FUT-01, FUT-02 |
| Datos | FUT-03 |
| Webhook | FUT-04, FUT-09 |
| WhatsApp | FUT-05, FUT-08 |
| Jugadores | FUT-06, FUT-18 |
| Partidos | FUT-07, FUT-12, FUT-13, FUT-17 |
| Resumen | FUT-10, FUT-15 |
| Automatización | FUT-11, FUT-14 |
| Panel | FUT-16, FUT-19 |
| Operación | FUT-20, FUT-21 |

## Camino crítico del MVP

FUT-02 → FUT-03 → FUT-07 → FUT-08 → FUT-09 → FUT-10, con FUT-01 y FUT-05 (la aprobación de la plantilla por Meta) corriendo en paralelo. **La aprobación de la plantilla puede tardar**, así que conviene enviarla a revisión cuanto antes.

## Notas del tablero

- Los tickets son **borradores** del proyecto, no issues, porque el repo es público y el tablero es privado.
- Cada borrador trae: épica, prioridad, dependencias, historia, criterios de aceptación y la ruta de su spec.
- El campo **Priority** y las fechas de inicio y fin (para el Roadmap) están rellenados.
- La columna Backlog muestra "21 / 5" porque la plantilla del tablero trae un límite de 5 por columna. Es solo un aviso visual y se puede subir o quitar en la configuración de la columna.

Cómo se trabaja cada ticket: [[Desarrollo con SDD]]. Fechas: [[Roadmap]].

_Última revisión: 2026-11-08_
