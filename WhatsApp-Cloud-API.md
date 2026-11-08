# WhatsApp Cloud API

Lo que hay que saber de WhatsApp para entender el bot.

## Conceptos

| Concepto | Qué es aquí |
|---|---|
| **Cloud API** | La API oficial de Meta. Meta aloja la infraestructura; nuestro código solo llama a sus endpoints y recibe webhooks |
| **Número dedicado** | El bot usa un número aparte, no el personal de Anthony. Al inicio, el **número de prueba** que da Meta |
| **Destinatarios de prueba** | Con el número de prueba solo se puede escribir a los números que se registren (el de Anthony y 2–3 amigos) |
| **Plantilla (template)** | Mensaje preaprobado por Meta. Es la única forma de escribirle a alguien **fuera de la ventana de 24 h** |
| **Categoría Utility** | Plantillas transaccionales. Son más baratas y las que usamos. Si Meta las reclasifica como **Marketing**, cuestan más |
| **Ventana de 24 h** | Tras un mensaje del usuario se puede responder con texto libre durante 24 h; después, solo con plantillas |
| **Botones de respuesta rápida** | Hasta 3 botones en la plantilla. Al tocarlos llega un evento al webhook |
| **Webhook** | URL nuestra (`/api/wa`) donde Meta entrega mensajes y estados |

## Identificadores y credenciales (FUT-01)

- `PHONE_NUMBER_ID` y `WABA_ID` salen al crear la app de Meta y agregar WhatsApp.
- Un **token permanente de usuario del sistema** reemplaza al token temporal.
- Verificación de prueba: la plantilla `hello_world` debe llegarle a los destinatarios registrados.
- Todo secreto va en variables de entorno de Vercel (ver [[Infraestructura]]).

## La plantilla de invitación (FUT-05)

- Nombre: `invitacion_partido`, idioma español, categoría **Utility**.
- Variables: nombre, día, hora y cancha.
- Tres botones de respuesta rápida: **Voy**, **No voy**, **Tal vez**.
- Texto transaccional, **sin tono promocional**, para que no la reclasifiquen como Marketing. Si ocurre, se ajusta el texto y se reenvía.
- Debe quedar en estado **APPROVED**.

## El webhook (FUT-04, FUT-09)

| Paso | Regla |
|---|---|
| Verificación (GET) | Si `hub.verify_token` es correcto, responder `hub.challenge` con 200; si no, 403 |
| Firma (POST) | Si `X-Hub-Signature-256` es inválida, 401 y no guardar nada |
| Persistencia | Guardar el evento crudo en `wa_events` y responder 200 en menos de 2 s |
| Idempotencia | El mismo `wa_message_id` recibido dos veces se guarda una sola vez |
| Procesamiento | Con el `invitation_id` del botón, actualizar la invitación y confirmar al jugador |

Ejemplo de confirmación al jugador: "Listo, quedaste anotado para el jueves 8 pm".

## Mensajes que el bot entiende

| Quién | Mensaje | Efecto | Ticket |
|---|---|---|---|
| Jugador | Botón Voy / No voy / Tal vez | Registra la respuesta | FUT-09 |
| Jugador | Texto libre | Recordatorio de usar los botones | FUT-09 |
| Jugador | `BAJA` / `ALTA` | Desactiva o reactiva al jugador | FUT-18 |
| Organizador | `ESTADO` | Resumen: Van, No van, Tal vez, Sin responder | FUT-10 |
| Organizador | `RECORDAR`, `CERRAR`, `AYUDA` | Recordar a pendientes, cerrar el partido, listar comandos | FUT-15 |

Los comandos del organizador **solo se aceptan desde su número**. Un comando desconocido responde con la lista de comandos.

## Avisos al organizador

Cada respuesta puede generar un aviso corto al organizador (activado por defecto, configurable). **Ojo con la ventana de 24 h**: si el organizador no le ha escrito al bot en las últimas 24 h, el texto libre no llega. Ver [[Riesgos y preguntas abiertas]].

## Estados de entrega (FUT-20)

Los webhooks de estado (`sent`, `delivered`, `read`, `failed`) se guardan por invitación. Si más del 20 % de un envío falla, hay alerta.

## Costos

Colombia: unos **US$0.0008 por mensaje de utilidad**. Detalle y supuestos en [[Análisis y alternativas]].

## Pasar a producción (FUT-21)

- Número registrado y verificado.
- Nombre visible aprobado.
- Método de pago en la cuenta de WhatsApp Business.
- La plantilla aprobada funciona desde el número nuevo y llega a todos los jugadores.

Antes de eso, un mensaje privado de Anthony presentando el bot ayuda a que los amigos reconozcan el número.

_Última revisión: 2026-11-08_
