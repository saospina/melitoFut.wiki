# MelitoFut

Bot de WhatsApp que gestiona la asistencia a los partidos de fútbol amateur de un grupo de amigos. Invita a cada jugador **por privado** (sin grupo de WhatsApp), recibe su respuesta con **un toque** (Voy / No voy / Tal vez) y le entrega al organizador la lista de confirmados.

| | |
|---|---|
| **Organizador** | Anthony (único administrador) |
| **Jugadores** | 10–25 amigos, 1–3 partidos por semana |
| **Stack** | Next.js en Vercel · Supabase · WhatsApp Cloud API oficial |
| **Método** | Spec Driven Development |
| **Estado** | Backlog definido y agendado (21 tickets). Todavía no hay código. |
| **Primer hito** | MVP (FUT-01 a FUT-10), desde el 9 de noviembre de 2026 |

## Empieza por aquí

| Si quieres… | Lee |
|---|---|
| Entender qué problema resuelve y hasta dónde llega | [[Visión y alcance]] |
| Saber por qué se eligió la API de WhatsApp y no otra cosa | [[Análisis y alternativas]] |
| Ver cómo encajan las piezas | [[Arquitectura]] · [[Infraestructura]] · [[Ciclo de un partido]] |
| Conocer las tablas y los estados | [[Modelo de datos]] |
| Entender cómo funciona WhatsApp para este bot | [[WhatsApp Cloud API]] |
| Trabajar un ticket | [[Desarrollo con SDD]] · [[Backlog]] |
| Ver fechas y orden de entrega | [[Roadmap]] |
| Saber qué se decidió y qué falta decidir | [[Decisiones]] · [[Riesgos y preguntas abiertas]] |
| Aclarar un término | [[Glosario]] |
| Modificar esta wiki | [[Cómo editar esta wiki]] |

## Enlaces rápidos

- Repositorio: https://github.com/saospina/melitoFut
- Tablero del backlog (GitHub Project, privado): https://github.com/users/saospina/projects/5/views/1
- Roadmap (vista del proyecto): https://github.com/users/saospina/projects/5/views/4

## El proyecto en tres frases

1. Hoy Anthony contacta a sus amigos uno a uno por WhatsApp, varias veces por semana, para confirmar quién juega.
2. El bot lo hace por él: manda la invitación con botones, registra cada respuesta y le devuelve el resumen.
3. Cuesta centavos de dólar al mes y no obliga a nadie a instalar nada ni a unirse a un grupo.

_Última revisión: 2026-11-08_
