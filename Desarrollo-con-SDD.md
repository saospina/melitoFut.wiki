# Desarrollo con SDD

El proyecto sigue **Spec Driven Development**: cada ticket es la semilla de una spec, y **la spec manda sobre el código**.

## Flujo por ticket

| Paso | Archivo | Contenido |
|---|---|---|
| 1. **Spec** | `specs/FUT-XX-slug/spec.md` | Historia, criterios Given/When/Then, casos borde y lo que queda fuera |
| 2. **Plan** | `plan.md` | Decisiones técnicas: endpoints, tablas tocadas, payloads de Meta, variables de entorno |
| 3. **Tasks** | `tasks.md` | Pasos pequeños y verificables; cada criterio de aceptación tiene al menos un test |
| 4. **Implementación** | código | El agente (Claude Code u otro) implementa contra la spec |
| 5. **Verificación** | tests | Pasan los tests de aceptación y la spec se actualiza si algo cambió |

Encaja con GitHub Spec Kit: specify → plan → tasks → implement.

## Estructura del repositorio

```text
melitoFut/
├── CLAUDE.md                 # contexto corto para el agente
├── specs/
│   ├── constitution.md       # reglas fijas del proyecto
│   └── FUT-01-slug/          # una carpeta por ticket
│       ├── spec.md
│       ├── plan.md
│       └── tasks.md
└── docs/
    ├── architecture.md
    └── backlog.md
```

## Definición de Listo (para empezar un ticket)

- `spec.md` escrita.
- Criterios de aceptación testeables.
- Dependencias del ticket en estado Hecho.

## Definición de Hecho

- Criterios cubiertos por tests.
- Desplegado en Vercel.
- Probado con el número de prueba de Meta.
- Estado actualizado en el tablero.

## La constitución del proyecto

Reglas que ninguna spec puede contradecir:

- TypeScript en modo estricto.
- **Idempotencia** en todo lo que toca WhatsApp.
- Teléfonos en **E.164**.
- Fechas en UTC, mostradas en **America/Bogota**.
- Secretos solo en variables de entorno de Vercel.
- Plantillas de categoría Utility, sin tono promocional.
- Comandos del organizador solo desde su número.

## Plantilla de spec

```markdown
# FUT-XX · título

## Historia
Como <rol>, quiero <qué> para <por qué>.

## Criterios de aceptación
- Dado <contexto>, cuando <acción>, entonces <resultado>.

## Casos borde

## Fuera de alcance

## Dependencias

## Preguntas abiertas
```

## Trabajar con Claude Code

1. Elegir el siguiente ticket según [[Roadmap]] y confirmar que sus dependencias están Hechas.
2. Copiar historia y criterios de [[Backlog]] a `spec.md` y completar casos borde.
3. Aprobar la spec **antes** de pedir código.
4. Generar `plan.md` y `tasks.md`, implementar y verificar.
5. Actualizar el tablero y, si cambió algo de fondo, esta wiki.

El archivo `CLAUDE.md` de la raíz le da al agente el contexto y la regla de no escribir código sin spec aprobada.

## Tablero

Los 21 tickets están como borradores en el GitHub Project privado **MelitoFut** (el repo es público, por eso no son issues). Para convertir uno en issue cuando se empiece a trabajar: menú del ítem → "Convert to issue".

_Última revisión: 2026-11-08_
