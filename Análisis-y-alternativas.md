# Análisis y alternativas

Pregunta original: ¿cómo manejar mejor la asistencia sin grupo de WhatsApp? ¿Todo se puede hacer con la API de WhatsApp? ¿Qué otras opciones hay? Este es el resumen del análisis hecho el 2026-11-04.

## Comparación

| # | Opción | Cómo funciona | Costo | Problema principal | Veredicto |
|---|---|---|---|---|---|
| 1 | **API oficial de WhatsApp (Cloud API)** | Un bot escribe a cada amigo con botones Voy / No voy / Tal vez; la respuesta llega a un webhook y queda en base de datos | Centavos al mes | Número aparte, cuenta de Meta Business, plantilla aprobada, hospedar el webhook | **Elegida** |
| 2 | APIs no oficiales (Baileys, whatsapp-web.js, Whapi) | Usan el número personal; permiten encuestas | Bajo | Violan los términos de WhatsApp; riesgo de bloqueo del número personal | Descartada |
| 3 | Lista de difusión nativa | Un envío llega a cada uno como chat privado | Cero | Solo la reciben quienes tengan el número guardado; el conteo sigue siendo a mano | Descartada |
| 4 | Apps de equipos (Spond, TeamSnap, Heja) | Confirmación, recordatorios y cupos ya hechos; Spond es gratis | Cero o bajo | Todos tienen que instalar otra app y casi siempre 3 o 4 nunca la abren | Descartada |
| 5 | Lista de difusión + link a un formulario o página | Un link con confirmación de un toque | Cero | Algunos no abren links y hay que perseguirlos igual | Solución temporal |

## Por qué la opción 1

Es la única que cumple todo a la vez: sin grupo, sin app nueva, respuesta de un toque dentro de WhatsApp y conteo automático.

**Cómo funciona:** el bot le escribe a cada amigo por privado. Cada toque dispara un webhook, la respuesta se guarda y el bot le manda al organizador el resumen ("10/12 confirmados, falta 1 arquero").

### Costo

- Meta cobra por cada **mensaje de plantilla** enviado.
- Colombia es el mercado más barato: unos **US$0.0008 por mensaje de utilidad**.
- Con 15 amigos y 3 partidos por semana no se llega a **1 dólar al mes**.
- Un proveedor informó que Meta empezaría a cobrar también los mensajes de servicio dentro de la sesión desde el 1 de octubre de 2026. Aun así serían centavos. Verificar en la página oficial de precios de Meta, que se revisa cada trimestre.

### Fricciones aceptadas

- Hace falta un **número aparte**, no el personal.
- Hace falta una **cuenta de Meta Business** y que aprueben la plantilla.
- Hay que **hospedar el webhook** (Vercel, Supabase o n8n sirven).
- Los amigos verán un **número "del bot"**, no el de Anthony (mitigación en [[Riesgos y preguntas abiertas]]).
- La API oficial **no envía encuestas nativas**; los botones de respuesta rápida cumplen la misma función.

## Qué se hizo mientras se construye

Para tener algo la misma semana se propuso la opción 5: lista de difusión + link.

## Qué mirar si algo cambia

Si Meta sube precios o reclasifica las plantillas, la alternativa más cercana es seguir con difusión + link (opción 5) mientras se ajusta. Registrar el cambio en [[Decisiones]].

_Última revisión: 2026-11-08_
