# Riesgos y preguntas abiertas

## Riesgos

| Riesgo | Impacto | Mitigación |
|---|---|---|
| Meta reclasifica la plantilla como Marketing | Costo más alto y más fricción | Texto transaccional, sin promociones; tener una variante lista (FUT-05) |
| Los avisos al organizador caen fuera de la ventana de 24 h | El texto libre no llega | Escribirle al bot una vez al día o usar una segunda plantilla de utilidad para avisos |
| Cambios de precios de Meta (revisión trimestral) | Costos inesperados | Resumen de costos en FUT-20 |
| Los amigos no guardan ni reconocen el número del bot | Mensajes ignorados | Nombre visible claro y un mensaje de Anthony por privado presentando el bot |
| El número de prueba solo llega a unos pocos destinatarios registrados | El MVP no cubre a todos | Pilotear con 3–5 amigos; FUT-21 abre a todos |

Otros puntos a vigilar:

- La **aprobación de la plantilla** por Meta puede tardar y bloquea FUT-08 (ver [[Roadmap]]).
- Un proveedor informó que Meta cobraría también mensajes de servicio dentro de la sesión desde el 1 de octubre de 2026; verificar con la fuente oficial (ver [[Análisis y alternativas]]).

## Preguntas abiertas

- [ ] ¿Número dedicado: SIM nueva o número virtual?
- [ ] ¿El aviso por cada respuesta queda activo por defecto o solo el resumen?
- [ ] ¿Cuántas horas antes del partido se cierran las respuestas?

## Propuestas sin confirmar

Staging de Supabase, `pg_cron` con `pg_net` y nombres de rutas: ver [[Decisiones]].

## Cómo usar esta página

- Al resolver una pregunta, táchala (cambia `[ ]` por `[x]`), anota la respuesta y regístrala en [[Decisiones]].
- Al aparecer un riesgo nuevo, agrega una fila con impacto y mitigación.

_Última revisión: 2026-11-08_
