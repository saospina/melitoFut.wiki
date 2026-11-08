# Glosario

Términos que aparecen en la wiki, en orden alfabético. Si agregas uno, mantén el orden.

| Término | Significado |
|---|---|
| **Cloud API** | API oficial de WhatsApp Business alojada por Meta. Ver [[WhatsApp Cloud API]] |
| **Constitución** | `specs/constitution.md`: reglas fijas del proyecto que ninguna spec puede contradecir. Ver [[Desarrollo con SDD]] |
| **CRON_SECRET** | Secreto que protege la ruta `/api/cron` |
| **Definición de Hecho / de Listo** | Criterios para cerrar / empezar un ticket. Ver [[Desarrollo con SDD]] |
| **E.164** | Formato internacional de teléfono, p. ej. `+573001234567` |
| **Épica** | Agrupación de tickets por tema (Setup, Datos, Webhook, WhatsApp, Jugadores, Partidos, Resumen, Automatización, Panel, Operación) |
| **FUT-XX** | Identificador de un ticket del backlog. Ver [[Backlog]] |
| **Idempotencia** | Procesar dos veces el mismo evento da el mismo resultado que procesarlo una vez. Se logra con `wa_message_id` |
| **invitation_id** | Identificador de la invitación que viaja en el payload de cada botón |
| **MVP** | Producto mínimo: tickets P0 (FUT-01 a FUT-10) |
| **opted_in_at** | Momento en que el jugador aceptó recibir mensajes del bot |
| **pg_cron / pg_net** | Extensiones de Postgres para tareas programadas y llamadas HTTP. Ver [[Infraestructura]] |
| **PHONE_NUMBER_ID / WABA_ID** | Identificadores del número y de la cuenta de WhatsApp Business en Meta |
| **Plantilla (template)** | Mensaje preaprobado por Meta, necesario para escribir fuera de la ventana de 24 h |
| **Preview** | Despliegue de Vercel generado por cada pull request |
| **Respuesta rápida (quick reply)** | Botón dentro de una plantilla; al tocarlo llega un evento al webhook |
| **RLS** | Row Level Security: reglas de acceso por fila en Postgres |
| **rsvp_deadline** | Fecha límite para responder a un partido |
| **SDD** | Spec Driven Development: la spec se escribe y aprueba antes del código |
| **Service role** | Llave de Supabase con acceso total; solo se usa en el servidor |
| **Spec** | `spec.md` de un ticket: historia, criterios, casos borde y fuera de alcance |
| **Utility / Marketing** | Categorías de plantilla de Meta. Usamos Utility, que es transaccional y más barata |
| **Ventana de 24 h** | Tiempo tras un mensaje del usuario en que se puede responder con texto libre |
| **wa_events** | Tabla con el log crudo de los webhooks de Meta |
| **wa_message_id** | Identificador de un mensaje de WhatsApp; base de la idempotencia |
| **Waitlist** | Estado de una invitación que quedó en lista de espera por cupo lleno |
| **Webhook** | URL nuestra (`/api/wa`) donde Meta entrega mensajes y estados |

_Última revisión: 2026-11-08_
