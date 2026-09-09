# Architecture: the consolidated adroit.io codebase

## Done when

This page documents the live, consolidated codebase for the site that deploys adroit.io
(repository `tophersymps/adroitconsultingllc`). Every path, component, table and threshold
below was read from the source tree on `origin/main`. It is the single reference for how
the pieces fit: authored MDX content, the build-time content pipeline, the Next.js App
Router routes that render it, and the Supabase data layer behind the interactive surfaces.

> Scope note. This page covers the whole codebase. The four specialist follow-up pages go
> deeper on their slice: the content pipeline (MDX authoring and the publishing crons), the
> progress stores and account auth, the admin + course catalog model, and the testing story.
> See Home for the page map.

## Overview: a merged, content-driven Next.js site

The repository is a single Next.js application (App Router, React Server Components by
default) that hosts four surfaces under one host, resolved in `src/lib/nav.ts`:

| Surface | Route root | What it is |
|---|---|---|
| Marketing site | `/` plus service pages | Corporate home, three service pages (platform strategy, operational intelligence, digital experience), contact, privacy. Root `/` is the marketing home (ADR-003). |
| Field Notes | `/blog` | The blog. Article index, per-article pages, categories and tags, plus an RSS feed. |
| The Atlas | `/learn` | The learning platform. Course hub, per-course constellation tracker, knowledge checks, timed exam, certificate, and the profile sky. See the dedicated Atlas page. |
| Auth, profile and admin | `/login`, `/profile`, `/settings`, `/admin` | Accounts and the learner profile (constellations, Chronicle, rank), plus the internal admin surfaces for courses, users, offers, analytics, audit and access. |

The architecture is deliberately split between two sources of truth:

1. **Static, build-time content.** Blog posts and course lessons live as authored MDX
   files under `content/` and become typed static data modules at build time. Read-only,
   never served from a database.
2. **Supabase (Postgres) for the interactive layer.** Auth sessions, the DB course
   catalog and access entitlements, and the learner progress stores. This is what changes
   at runtime (a user signs in, completes a lesson, passes an exam, an admin launches a
   course).

A server-side access seam (`src/lib/access.ts`) sits between the two: it decides, per
request and per signed-in user, what is visible and accessible for every gated surface.

## System overview diagram

The diagram shows the whole pipeline: authored content flows through the build scripts
into static route data, the routes render the four client surfaces, and the interactive
surfaces read and write the Supabase backing through the server-only API layer.

![Consolidated site architecture](assets/diagram-architecture.png)

## Directory map (key roots)

| Path | Role |
|---|---|
| `src/app/` | Next.js App Router pages and layouts for every surface. One folder per route segment (for example `blog/`, `learn/`, `admin/`). |
| `src/components/` | React components. Notable groups: `Constellations/` (star charts, Chronicle, streaks, certificate celebration), `Learn/` (hub cards, syllabus), `Progress/` (quiz and exam widgets, certificate, gate states), `Admin/`, `Catalog/`. |
| `src/lib/` | Server-side logic and data access. `supabase/` (the three Supabase clients), `access.ts` (the access seam), `quiz.ts` / `certificate.ts` (progression thresholds), `completion.ts` (progress derivation), `catalog.ts`, plus many `*.test.ts` companions. |
| `src/data/` | Generated typed content modules: `posts.ts` (Field Notes) and `learn.ts` (Atlas series and lessons), plus `types.ts`. Never hand-edit these. |
| `content/` | Authored content. `content/blog/*.mdx` for Field Notes and `content/learn/<series>/` for Atlas series (lessons, quizzes, checks, exam). |
| `scripts/` | Build and content tooling. `build-posts.js`, `build-learn.js` generate `src/data/*.ts`. Also publisher-side generators and auditors. |
| `supabase/` | `migrations/` holds the SQL schema, plus `config.toml`. |
| `docs/` | Architecture, design and implementation-plan documents. |

## Content pipeline (build time)

Field Notes and The Atlas content is authored as Markdown/MDX in `content/`, then compiled
into typed static data at build time:

- `scripts/build-posts.js` reads `content/blog/*.mdx` frontmatter and emits
  `src/data/posts.ts`.
- `scripts/build-learn.js` reads `content/learn/<series>/*.mdx` (and each `series.json`)
  and emits `src/data/learn.ts`, plus a flat lesson list.
- The `package.json` `prebuild` hook runs both: `node scripts/build-posts.js && node
  scripts/build-learn.js`. `npm run build` runs prebuild first.

Both generated files open with a banner warning that they are generated and must not be
hand-edited; regenerate by running prebuild. The Atlas page and the content-pipeline page
describe the ordering contracts (lesson number ascending) and the verify gates in detail.

## Routes (client-facing surface split)

The marketing and blog routes are read-only static content. The Atlas routes are dynamic
because they resolve the signed-in user's access and progress from the request's HttpOnly
session at request time (each page sets `export const dynamic = "force-dynamic"`).

| Route | Purpose | Auth / access |
|---|---|---|
| `/` | Marketing home | public |
| `/platform-strategy`, `/operational-intelligence`, `/digital-experience` | Service pages (Services dropdown) | public |
| `/contact`, `/privacy` | Contact form, privacy policy | public |
| `/blog`, `/blog/[slug]`, `/blog/categories`, `/tags` | Field Notes index, article, categories, tags | public |
| `/feed.xml` | Field Notes RSS feed | public |
| `/learn` | Atlas course hub (bucketed by DB catalog sections/groups) | gate: guest-locked vs signed-in, `CardGateState` |
| `/learn/[series]` | Course outline + constellation tracker | access seam; not-launched 404s |
| `/learn/[series]/[slug]` | A lesson page | access seam |
| `/learn/[series]/check/[n]` | A knowledge check | signed-in + access seam |
| `/learn/[series]/exam` | Timed cert-prep exam | signed-in + all checks passed + access seam |
| `/learn/[series]/certificate` | Certificate of completion | signed-in + eligible + access seam |
| `/login`, `/forgot-password`, `/reset-password` | Auth flows | public (action) |
| `/profile` | Learner profile sky: constellations, Chronicle, rank | signed-in |
| `/settings` | Account settings | signed-in |
| `/admin/*` | Admin: courses, offers, users, analytics, audit, access | admin only |
| `/api/*` | Server-only API routes (auth, progress, quiz, admin, contact) | varies; server enforces |

## Supabase data stores

The database is described by SQL migrations under `supabase/migrations/`. Two families of
tables back the interactive layer: the **course catalog / platform** tables (what is
launchable and who may read it) and the **learner progress** tables (what a user has done).
All are RLS-protected; the server-side seam is the authoritative gate and RLS is
defense-in-depth.

| Store | Migration | Written by | Trusted for | Purpose |
|---|---|---|---|---|
| `courses` | 008, 009 | admin (server) | lifecycle + access | One row per course, keyed by `series_slug` to the content dir. `status` (`pending`/`live`/`archived`) is the launch gate; `access_model` (`free`/`subscription`/`one-time`/`sub-or-one-time`/`granted`) governs visibility. `granted` is stealth invite-only. Org and profile fields live here (009). |
| `catalog_sections`, `catalog_groups` | 009 | admin | catalog bucketing | Top-level Learn sections (Certifications, Tracks, Learning Paths) and groups under them. The hub buckets purely from these rows. |
| `course_prerequisites` | 009 | admin | prerequisite gating | Structured "this course requires course X" joins; drives the outline prerequisites section and unlock gating. |
| `user_roles` | 008 | admin | admin/member | Who is an admin. No row means member. |
| `user_entitlements` | 008 | admin | access grants | Granted and one-time access to a course. Revoke is a soft delete (`revoked_at`). |
| `subscriptions` | 008 | (read-only this build) | subscription access | Active/trialing subscription rows. |
| `admin_audit_log` | 008 | admin (server) | audit | Every admin mutation appends one row. |
| `read_progress` | 001 | owner via server route (RLS owner scope) | read tracking | Which blog posts and lessons a user has read. |
| `lesson_completion` | 001 | owner (server) | current lesson state | Which lessons are complete right now. Lights constellation stars; single current-state store shared by the course tracker and profile sky. |
| `completion_events` | 009, 010, 012 | server only | streaks, rank, Chronicle | Append-only milestone log (lesson/course/quiz/exam/certificate). Migration 012 makes it server-write-only. Streak, rank and time-to-complete are derived from it in code. |
| `quiz_run` | 004, 006 | server only | stats display | One row per completed quiz/exam run. Never trusted for a pass decision. |
| `quiz_attempt` | 001, 002, 006 | server only | the single authority for a check or exam pass | Per-question graded answers. The exam unlock, certificate eligibility and exam pass all derive from these server-graded rows, never from client data. |

The progress-store ownership model is covered in depth on the Auth and user-progress page.

## Supabase clients (three, each with a role)

`src/lib/supabase/` exposes three clients with distinct trust boundaries:

- `client.ts` - the browser singleton used by client components.
- `server.ts` - `getSupabaseServerClient()`: a cookie-bound server client built with
  `@supabase/ssr` over `next/headers` cookies. Reads are RLS-scoped to the real signed-in
  user. Fails closed if env is absent.
- `service.ts` - `getSupabaseServiceClient()`: the service-role client carrying
  `BYPASSRLS`. Used for server-authoritative writes after the user's identity and
  entitlement are already resolved (quiz grading, completion-event append, admin writes).

The HttpOnly session cookie is the single source of the current user on every gated
surface. Because progress and catalog writes that must not be forged are written only
through the service client (which ignores RLS), removing the client INSERT policies in
migrations 006 and 012 does not break the server - it just closes the path where a raw
client could forge rows for itself.

## Access and progression decisions are server-side

A learner never tells the server "I passed". Every gating decision is derived:

- Course visibility and access resolve through `src/lib/access.ts` (`accessSeam`,
  `decideCourseAccess`) against `courses.status`, `access_model`, entitlements and
  subscriptions.
- Check and exam passes derive from the graded `quiz_attempt` rows
  (`src/lib/quiz.ts` `scoreQuizAttemptRows`, with a full-canonical-coverage guard).
- Certificate eligibility is computed on demand (`src/lib/certificate.ts`) with the
  80% check / 72% exam thresholds; there is no certificates table.
- Rank and streaks derive purely from the append-only `completion_events` log
  (`src/lib/completion.ts` `deriveProgress`).

This separation is what keeps the public content honest and the gated claims
server-authoritative. For the course progression rules and the rank ladder, see the next
page on The Atlas.

## See also

- [[Learn-Atlas-and-Course-Progression]] - the learning platform in detail
- [[Auth-and-User-Progress]] - accounts, HttpOnly sessions, progress stores and the profile
- [[Admin-and-Course-Catalog]] - the admin surfaces and the catalog model
- [[Content-Pipeline]] - MDX authoring and the publishing crons
