# Cómo editar esta wiki

Esta wiki está pensada para cambiarse fácil. Una página = un tema, tablas y listas en vez de párrafos largos, y diagramas escritos como texto.

## Qué vive dónde

| Qué | Dónde está la fuente de verdad |
|---|---|
| Backlog vivo, estados y fechas | [Tablero del GitHub Project](https://github.com/users/saospina/projects/5) |
| Reglas técnicas fijas | `specs/constitution.md` en el repositorio |
| Spec de cada ticket | `specs/FUT-XX-slug/spec.md` en el repositorio |
| Contexto para el agente | `CLAUDE.md` en el repositorio |
| Explicación, diagramas, decisiones, riesgos, glosario | **Esta wiki** |

Si la wiki y el tablero difieren en el estado de un ticket, **manda el tablero**.

## Cómo editar

**Desde el navegador:** abre la página, pulsa **Edit**, cambia el texto, escribe un mensaje de commit corto y guarda. Para una página nueva, **New Page**.

**Desde git:** la wiki es un repositorio.

```bash
git clone https://github.com/saospina/melitoFut.wiki.git
cd melitoFut.wiki
# editar los .md
git add -A && git commit -m "Describe el cambio" && git push
```

## Cuándo actualizar qué

| Cambió… | Actualiza |
|---|---|
| El texto o los criterios de un ticket | [[Backlog P0 MVP]], [[Backlog P1]] o [[Backlog P2]] |
| Una fecha o el orden de entrega | [[Roadmap]] y [[Backlog]] |
| Una pieza del stack o cómo se conectan | [[Arquitectura]], [[Infraestructura]] y [[Decisiones]] |
| Una tabla, un campo o un estado | [[Modelo de datos]] y [[Ciclo de un partido]] |
| Algo de WhatsApp (plantilla, comando, regla) | [[WhatsApp Cloud API]] |
| Se tomó una decisión | [[Decisiones]] |
| Apareció un riesgo o se resolvió una pregunta | [[Riesgos y preguntas abiertas]] |
| Aparece un término nuevo | [[Glosario]] |
| Se agrega una página | La barra lateral (`_Sidebar`) y el mapa de [[Home]] |

## Convenciones

- **Idioma:** español.
- **Nombres de página:** claros y en español, con mayúscula inicial. Para enlazar entre páginas usa `[[Nombre de la página]]`.
- **Estructura de cada página:** título, una frase de qué trata, secciones con `##`, y al final enlaces a páginas relacionadas y la fecha de última revisión.
- **Preferir tablas y listas** a párrafos largos.
- **Lo no confirmado** se marca como **Propuesto** y se registra en [[Decisiones]].
- **Diagramas:** en Mermaid, dentro de un bloque de código con el lenguaje `mermaid`. Se editan como texto; GitHub los dibuja.
- **Tickets:** siempre con su identificador (`FUT-12`), sin copiar los criterios en más de un lugar.
- **No guardar secretos** (tokens, llaves, números reales) en la wiki. Los nombres de variables sí.

## Plantilla de página nueva

```markdown
# Título

Una frase de qué trata esta página.

## Sección

- Punto
- Punto

Ver también: [[Otra página]]

_Última revisión: AAAA-MM-DD_
```

## Ejemplo de diagrama Mermaid

````markdown
```mermaid
flowchart LR
  A["Organizador"] --> B["Bot"]
  B --> C["Jugadores"]
```
````

## Lista de verificación antes de guardar

- [ ] ¿Los enlaces `[[ ]]` apuntan a páginas que existen?
- [ ] ¿Actualicé la fecha de última revisión?
- [ ] ¿Agregué la página a la barra lateral si es nueva?
- [ ] ¿Marqué como Propuesto lo que aún no está decidido?

_Última revisión: 2026-11-08_
