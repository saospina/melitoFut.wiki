# Infraestructura

Dónde corre cada cosa, cómo se despliega y qué secretos hacen falta.

## Diagrama

```mermaid
flowchart LR
  subgraph GH["GitHub"]
    REPO["Repo saospina/melitoFut"]
    CI["GitHub Actions: lint, typecheck, tests"]
    PROJ["Project MelitoFut: backlog y roadmap"]
  end

  subgraph VERCEL["Vercel"]
    PROD["Produccion (main): Next.js + API routes"]
    PREV["Preview (cada PR)"]
    ENVV["Variables de entorno (solo servidor)"]
  end

  subgraph SUPA["Supabase"]
    SPROD["Proyecto prod: Postgres + Auth"]
    SSTG["Proyecto staging (propuesto)"]
    PGC["pg_cron + pg_net (propuesto)"]
  end

  subgraph META["Meta WhatsApp Cloud API"]
    WABA["WhatsApp Business Account: numero + verificacion"]
    TPL["Plantillas Utility con botones"]
  end

  PL["Jugadores (WhatsApp)"]

  REPO --> CI
  REPO -->|push a main| PROD
  REPO -->|pull request| PREV
  PROD -->|supabase-js| SPROD
  PREV -.->|supabase-js| SSTG
  PGC -->|HTTP con CRON_SECRET| PROD
  ENVV --> PROD
  PROD -->|envia mensajes| WABA
  WABA -->|webhook HTTPS a /api/wa| PROD
  WABA --- TPL
  WABA <-->|mensajes| PL
```

## Entornos

| Entorno | Código | Datos | Estado |
|---|---|---|---|
| Producción | Vercel, rama `main` | Supabase prod | Definido (FUT-02) |
| Preview | Vercel, cada pull request | Supabase **staging** | **Propuesto**, no confirmado |
| Desarrollo local | `supabase db reset` con datos semilla (3 jugadores y 1 partido) | Supabase local | Definido (FUT-03) |

## Despliegue

1. Push a `main`.
2. GitHub Actions corre **lint, typecheck y tests** (FUT-02).
3. Si pasan, Vercel despliega producción.
4. Cada pull request genera un preview.

Las migraciones de base de datos van versionadas; `supabase db reset` debe reconstruir todo (FUT-03).

## Variables de entorno

Los valores viven **solo en Vercel**, nunca en el repo.

| Variable | Para qué |
|---|---|
| `WA_ACCESS_TOKEN` | Token permanente de usuario del sistema (Meta) |
| `WA_APP_SECRET` | Validar la firma `X-Hub-Signature-256` del webhook |
| `WA_VERIFY_TOKEN` | Responder la verificación `hub.verify_token` (GET) |
| `SUPABASE_SERVICE_ROLE_KEY` | Acceso del servidor a Postgres |
| `CRON_SECRET` | Proteger `/api/cron` |

Además se necesitan `PHONE_NUMBER_ID` y `WABA_ID`, que salen de FUT-01.

## Propuesto, por confirmar

- Proyecto de **Supabase de staging** para las previews de PR.
- **`pg_cron` + `pg_net`** como mecanismo concreto para llamar a `/api/cron`. El backlog solo dice "cron de Supabase".
- Nombre y alcance exacto de las rutas `/api/wa` y `/api/cron`.

Cuando se confirme o descarte algo de esta lista, actualiza esta página y registra la decisión en [[Decisiones]].

## Costos

- Vercel y Supabase: por definir según el plan elegido.
- WhatsApp: centavos de dólar al mes en plantillas de utilidad (ver [[Análisis y alternativas]]). El monitoreo de costos llega con FUT-20.

Ver también: [[Arquitectura]] · [[WhatsApp Cloud API]]

_Última revisión: 2026-11-08_
