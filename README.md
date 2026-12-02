# SEATs Inc Career

Career site for S.E.A.T.S Inc. Next.js (App Router) + Drizzle/Postgres, deployed to Cloudflare Workers via OpenNext.

## Getting started

```bash
cp .env.example .env.local   # leave DATABASE_URL empty to use the embedded PGlite DB
npm install
npm run db:migrate           # create the local DB schema
npm run db:import-jobs       # seed jobs from data/wp-export
npm run dev
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` / `build` / `start` | Next.js dev server / production build / serve build |
| `npm run lint` / `typecheck` | ESLint / `tsc --noEmit` |
| `npm run db:generate` / `db:migrate` / `db:import-jobs` | Drizzle migrations and seed data |
| `npm run cf:build` / `cf:preview` / `cf:deploy` | Cloudflare (OpenNext) build, preview, deploy |
| `npm run export:live` | Re-scrape the legacy WordPress site into `data/wp-export` |

## Project structure

```
.
├── src/
│   ├── app/                  Routing only: pages, layouts, metadata files (icon, robots)
│   │   └── (site)/           Public site route group (/, /jobs, /jobs/[slug])
│   ├── features/             Code grouped by feature; each owns its UI, logic and data
│   │   ├── jobs/
│   │   │   ├── components/   JobCard, ApplyForm, JobsFilters, OpenPositionsLive, ...
│   │   │   ├── lib/          jobs loading, formatting, URL helpers, departments
│   │   │   └── actions.ts    Server actions
│   │   └── home/
│   │       ├── components/   Hero, gallery, carousel, social feed, ...
│   │       └── content.ts    Static home-page content
│   ├── components/
│   │   └── layout/           Site chrome shared by all pages (Header, Footer, ...)
│   ├── hooks/                Shared React hooks
│   ├── lib/                  Shared, feature-agnostic utilities (links, sanitize, settings, ttl-cache)
│   └── db/                   Drizzle client and schema
├── drizzle/                  Generated SQL migrations (drizzle-kit)
├── scripts/
│   ├── db/                   migrate, import-jobs, script-db (CLI database access)
│   └── export/               One-off legacy WordPress export (Python)
├── data/
│   └── wp-export/            Raw WordPress export (HTML/JSON/CSS) used to seed jobs
├── public/                   Static assets served as-is (media/ keeps legacy WP upload URLs)
└── *.config.* / wrangler.jsonc   Tooling and deployment configuration
```

### Conventions

- Import with the `@/` alias (maps to `src/`), e.g. `@/features/jobs/lib/jobs`.
- Keep `app/` thin: routes compose feature components, they don't hold business logic.
- Put code in the feature that owns it. Move it to `components/`, `hooks/` or `lib/` only once a second feature needs it.
- Features may import from shared folders; shared folders must not import from features.
