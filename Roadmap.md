# Roadmap

Calendario propuesto para entregar los 21 tickets. Asume empezar el **lunes 9 de noviembre de 2026** a ritmo de proyecto paralelo. Son fechas tentativas y se pueden mover.

> Vista viva en el [Roadmap del proyecto](https://github.com/users/saospina/projects/5/views/4) (agrupado por prioridad, ordenado por fecha de inicio, zoom trimestral).

## Fases

| Fase | Ventana | Tickets | Resultado |
|---|---|---|---|
| **P0 · MVP** | 9 al 23 de nov | FUT-01 a FUT-10 | El bot invita, registra respuestas y manda el resumen |
| **P1** | 24 de nov al 15 de dic | FUT-11 a FUT-16 | Recordatorios, cupo, recurrentes, comandos y panel |
| **P2** | 16 al 29 de dic | FUT-17 a FUT-21 | Cancelaciones, bajas, estadísticas, monitoreo y número de producción |

## Línea de tiempo

```mermaid
gantt
  title Roadmap MelitoFut
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  section P0 MVP
  FUT-01 App de Meta y numero de prueba :f01, 2026-11-09, 2026-11-10
  FUT-02 Repo base :f02, 2026-11-09, 2026-11-10
  FUT-03 Modelo de datos :f03, 2026-11-11, 2026-11-12
  FUT-04 Webhook seguro :f04, 2026-11-13, 2026-11-15
  FUT-05 Plantilla aprobada :f05, 2026-11-11, 2026-11-13
  FUT-06 Registro de jugadores :f06, 2026-11-14, 2026-11-15
  FUT-07 Crear partido :f07, 2026-11-14, 2026-11-15
  FUT-08 Enviar invitaciones :f08, 2026-11-16, 2026-11-18
  FUT-09 Registrar respuesta :f09, 2026-11-19, 2026-11-21
  FUT-10 Resumen al organizador :f10, 2026-11-22, 2026-11-23
  section P1
  FUT-11 Recordatorio automatico :f11, 2026-11-24, 2026-11-26
  FUT-12 Cupo y lista de espera :f12, 2026-11-27, 2026-11-29
  FUT-13 Cambio de respuesta :f13, 2026-11-30, 2026-12-01
  FUT-14 Partidos recurrentes :f14, 2026-12-02, 2026-12-05
  FUT-15 Comandos por WhatsApp :f15, 2026-12-06, 2026-12-08
  FUT-16 Panel web :f16, 2026-12-09, 2026-12-15
  section P2
  FUT-17 Cancelar y avisar :f17, 2026-12-16, 2026-12-17
  FUT-18 Baja voluntaria :f18, 2026-12-18, 2026-12-19
  FUT-19 Estadisticas :f19, 2026-12-20, 2026-12-22
  FUT-20 Monitoreo y costos :f20, 2026-12-23, 2026-12-26
  FUT-21 Numero de produccion :f21, 2026-12-27, 2026-12-29
```

## Fechas por ticket

| Ticket | Prioridad | Inicio | Fin |
|---|---|---|---|
| FUT-01 | P0 | 2026-11-09 | 2026-11-10 |
| FUT-02 | P0 | 2026-11-09 | 2026-11-10 |
| FUT-03 | P0 | 2026-11-11 | 2026-11-12 |
| FUT-04 | P0 | 2026-11-13 | 2026-11-15 |
| FUT-05 | P0 | 2026-11-11 | 2026-11-13 |
| FUT-06 | P0 | 2026-11-14 | 2026-11-15 |
| FUT-07 | P0 | 2026-11-14 | 2026-11-15 |
| FUT-08 | P0 | 2026-11-16 | 2026-11-18 |
| FUT-09 | P0 | 2026-11-19 | 2026-11-21 |
| FUT-10 | P0 | 2026-11-22 | 2026-11-23 |
| FUT-11 | P1 | 2026-11-24 | 2026-11-26 |
| FUT-12 | P1 | 2026-11-27 | 2026-11-29 |
| FUT-13 | P1 | 2026-11-30 | 2026-12-01 |
| FUT-14 | P1 | 2026-12-02 | 2026-12-05 |
| FUT-15 | P1 | 2026-12-06 | 2026-12-08 |
| FUT-16 | P1 | 2026-12-09 | 2026-12-15 |
| FUT-17 | P2 | 2026-12-16 | 2026-12-17 |
| FUT-18 | P2 | 2026-12-18 | 2026-12-19 |
| FUT-19 | P2 | 2026-12-20 | 2026-12-22 |
| FUT-20 | P2 | 2026-12-23 | 2026-12-26 |
| FUT-21 | P2 | 2026-12-27 | 2026-12-29 |

## Cómo mover una fecha

1. Cambia las fechas en el tablero (campos de inicio y fin del ítem); el Roadmap del proyecto se actualiza solo.
2. Cambia aquí la fila de la tabla y la línea del diagrama.
3. Si el cambio afecta a otros tickets por dependencias, revisa [[Backlog]].

## Hitos a vigilar

- **Aprobación de la plantilla (FUT-05):** depende de Meta y puede tardar; enviarla a revisión apenas FUT-01 esté listo.
- **Fin del MVP (23 de nov):** punto para pilotear con 3–5 amigos usando el número de prueba.
- **Número de producción (FUT-21):** abre el bot a todo el grupo.

_Última revisión: 2026-11-08_
