# Decisiones

Registro de decisiones del proyecto. Una fila por decisión; no se borran, se marcan como **Reemplazada** y se enlaza la nueva.

## Tomadas

| ID | Decisión | Fecha | Por qué | Alternativas descartadas |
|---|---|---|---|---|
| D-01 | Usar la **WhatsApp Cloud API oficial** con botones de respuesta rápida | 2026-11-04 | Única opción que cumple: sin grupo, sin app nueva, un toque y conteo automático | APIs no oficiales (riesgo de bloqueo), lista de difusión (conteo a mano), Spond/TeamSnap/Heja (otra app), difusión + link (hay que perseguir) |
| D-02 | Escribir con **plantillas de categoría Utility** | 2026-11 | Permiten escribir fuera de la ventana de 24 h y son las más baratas; costo esperado de centavos al mes | Mensajes de texto libre (solo dentro de la ventana), plantillas Marketing (más caras) |
| D-03 | **Next.js (route handlers) en Vercel + Supabase** | 2026-11 | Menos piezas que operar; Supabase da Postgres, Auth y cron | Backend propio |
| D-04 | **Spec Driven Development**: un `spec.md` por ticket y una constitución del proyecto | 2026-11 | La spec manda sobre el código y cada criterio tiene un test | Implementar directo desde el ticket |
| D-05 | Número **dedicado** al bot, empezando con el número de prueba de Meta | 2026-11 | No exponer el número personal; pilotear con 3–5 amigos | Usar el número personal |
| D-06 | El backlog vive como **borradores en un GitHub Project privado** | 2026-11 | El repositorio es público y no se quiere exponer el backlog ahí | Issues en el repo |
| D-07 | Los **avisos y comandos del organizador** pasan por el chat del bot, además del panel | 2026-11 | Evita abrir un panel para lo básico | Solo panel web |
| D-08 | Esta **wiki** documenta el proyecto para humanos; el repo guarda `CLAUDE.md`, `specs/` y `docs/` para el agente | 2026-11-08 | Cada audiencia con su formato | Un solo lugar para todo |

## Propuestas pendientes de confirmar

| ID | Propuesta | Dónde se decide |
|---|---|---|
| P-01 | Proyecto de Supabase de **staging** para las previews de PR | Spec de FUT-02 |
| P-02 | **`pg_cron` + `pg_net`** para llamar a `/api/cron` | Spec de FUT-11 |
| P-03 | Nombre y alcance exacto de las rutas `/api/wa` y `/api/cron` | Specs de FUT-04 y FUT-11 |
| P-04 | Fechas del [[Roadmap]] (asumen empezar el 9 de nov) | Revisión del roadmap |

Preguntas aún sin responder: [[Riesgos y preguntas abiertas]].

## Plantilla para una decisión nueva

```text
| D-NN | Qué se decidió | AAAA-MM-DD | Por qué | Qué se descartó |
```

Al registrar una decisión, revisa si cambia [[Arquitectura]], [[Infraestructura]] o el [[Backlog]].

_Última revisión: 2026-11-08_
