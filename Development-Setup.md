# Development Setup

How to get the consolidated Adroit Consulting site running locally. This is the merged site that deploys to [adroit.io](https://adroit.io) from the repository `tophersymps/adroitconsultingllc`. The steps below are read from the live repo (package.json scripts, source env usage, and the migration docs) so they match the current code.

## Prerequisites

- Node.js 20 or newer (the repo uses Next.js 16 and TypeScript 5).
- npm (the lockfile is committed; install with `npm ci`).
- A Supabase project for the auth, catalog, and progress stores (see Environment variables).
- The Supabase CLI if you need to apply the SQL migrations locally.

## 1. Clone and install

```bash
git clone https://github.com/tophersymps/adroitconsultingllc.git
cd adroitconsultingllc
npm ci
```

Use `npm ci`, not `npm install`, so you install exactly the locked dependency tree in `package-lock.json`.

## 2. Environment variables

The app reads its Supabase connection from environment variables. Create a `.env.local` file in the repo root (it is git-ignored and never committed). Two variables are required:

| Variable | Where it is used | Value to provide |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Public client and server Supabase clients (`src/lib/supabase/client.ts`, `server.ts`, `service.ts`) | Your Supabase project URL, for example `https://<project-ref>.supabase.co`. |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only admin client (`src/lib/supabase/service.ts`) | The project service-role key. This is a SERVER-ONLY secret with admin privileges; never expose it to the client bundle or commit it. |

Example `.env.local` (placeholders only, never your real keys):

```bash
NEXT_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

Other environment references in the code (for example `NEXT_PUBLIC_SITE_URL`) are optional and used for specific features; the two Supabase variables above are the ones needed to run the auth-gated site. Keep `.env.local` out of version control (the repo git-ignores `.env*`).

## 3. Run the dev server

```bash
npm run dev
```

This starts `next dev`. The app runs on `http://localhost:3000` by default. Note on shared dev servers: when more than one developer or agent runs the dev server on the same host, each needs its own port. Use the project's shared dev-server helper (`~/.hermes/scripts/ensure-next-dev.sh <port> <project_dir>`) to start and reuse a Next dev server on a specific port, rather than launching a second `next dev` on the default port that conflicts with an existing instance.

## 4. Regenerate data, then build and test

The typed static datasets are generated from the MDX content before a production build:

| Command | What it does |
|---|---|
| `npm run prebuild` | Runs `node scripts/build-posts.js` and `node scripts/build-learn.js`, regenerating `src/data/posts.ts` and `src/data/learn.ts` from the MDX in `content/`. Run this before building or after any content change. |
| `npm run build` | Runs prebuild, then `next build`. The production build. |
| `npm test` | Runs the Vitest suite (see [[Testing]]). |
| `npm run lint` | Runs ESLint. |
| `npm run dev` | Starts the Next dev server. |
| `npm run start` | Starts a production server for an already-built app. |
| `npm run test:watch` | Runs Vitest in watch mode. |
| `npm run constellation:pool` | Runs `scripts/constellation-sync.ts` (constellation pool sync utility). |

Because `npm run build` already runs prebuild, a plain `npm run build` regenerates the data files for you. Run `npm run prebuild` explicitly when you change content and want to update the generated files (or the tests that read them) without a full build.

## 5. Apply database migrations

The database schema ships as SQL files in `docs/`. The current consolidated migrations are `docs/009-learn-catalog.sql` (the course catalog: `catalog_sections`, `catalog_groups`, `courses`) and `docs/010-constellation-foundation.sql` (widened `completion_events` for quiz/exam/certificate milestones). The same SQL is mirrored under `supabase/migrations/`. Apply them to your Supabase database with the Supabase CLI:

```bash
supabase db push
```

The supabase project config (`supabase/config.toml`) sets `project_id` and local ports. Apply the numbered `docs/0*.sql` migrations before running features that depend on the newer tables and columns; the code fails soft until the schema is present.

## Useful files to know

- `package.json` - scripts and dependencies.
- `vitest.config.mts` - Vitest configuration (jsdom, `@` alias to `src/`, setup file).
- `next.config.ts` - Next.js configuration.
- `src/data/posts.ts`, `src/data/learn.ts` - generated content datasets; never hand-edit (regenerate).
- `docs/` - architecture notes and the SQL migrations.
- `supabase/` - migrations mirror and local config.
