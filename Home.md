# Home

Welcome to the engineering wiki for the **Adroit Consulting site**, the live consolidated
codebase that deploys [adroit.io](https://adroit.io) (repository
`tophersymps/adroitconsultingllc`). This is a single Next.js (App Router) application
built on two sources of truth: authored MDX content turned into typed static data at build
time, and a Neon (Postgres) layer for auth, the course catalog, and learner progress - Neon
Managed Better Auth plus the Neon Data API since release v1.1.0 (2026-10-25), which moved the
site off Supabase. The most recent release is v1.2.0 (2026-10-26), Learn-UX-Exam-Naming, which
reorders a lesson page so sources come last, puts knowledge checks into the syllabus timeline,
and makes exam naming kind-aware. See the [[Changelog]] for both releases.

The wiki is organized by surface. Everything here is written against the current
consolidated site, so it reflects how adroit.io is actually built today.

## What adroit.io is

The site hosts four surfaces under one host, resolved in `src/lib/nav.ts`:

| Surface | Route | What it is |
|---|---|---|
| Marketing site | `/` plus service pages | Corporate home plus three service pages (platform strategy, operational intelligence, digital experience), contact and privacy. |
| Field Notes | `/blog` | The blog. Article index, per-article pages, categories, tags, and an RSS feed. |
| The Atlas | `/learn` | The learning platform. Course hub, per-course constellation tracker, knowledge checks, timed cert-prep exam, certificate, and the learner profile sky. |
| Auth, profile and admin | `/login`, `/profile`, `/settings`, `/admin` | Accounts and the learner profile, plus the internal admin surfaces for courses, users, offers, analytics, audit and access. |

Two independent layers back these surfaces:

- **Static, build-time content.** Blog posts and course lessons live as authored MDX under
  `content/` and become typed static data modules at build time (`src/data/posts.ts`,
  `src/data/learn.ts`). Read-only, never served from a database.
- **Supabase for the interactive layer.** Auth sessions, the DB course catalog and access
  entitlements, and the learner progress stores. This is what changes at runtime.

A server-side access seam (`src/lib/access.ts`) sits between them and decides, per request
and per signed-in user, what is visible and accessible on every gated surface.

## Page map

| Page | What it covers |
|---|---|
| [[Architecture]] | How the whole consolidated codebase fits together: content to build to routes to Supabase, the three client surface groups, the access seam, and the key directories and data stores. |
| [[Content-Pipeline]] | How content gets from an author's draft to a live page: MDX authoring, the verify gates, build-time generation, and the Daily Planet content crons that push to `main` for Vercel auto-deploy. |
| [[Learn-Atlas-and-Course-Progression]] | The Atlas in detail: the seven content series, how each course renders as a star constellation, and the server-authoritative path from lesson to knowledge check to timed exam to certificate, plus the rank ladder. |
| [[Auth-and-User-Progress]] | Accounts and progress: Supabase auth with an HttpOnly session, the four learner-progress stores and which one is authoritative for each claim, and the profile's full-sky constellation, Chronicle and rank. |
| [[Admin-and-Course-Catalog]] | The internal `/admin` surfaces and the database course-catalog model they share with the public Learn hub, including the `status` vs `access_model` distinction. |
| [[Development-Setup]] | How to get the site running locally: clone, install, environment variables, dev server, build/test, and applying database migrations. |
| [[Testing]] | The Vitest suite, the generated-data staleness pitfall, the build-time content scripts, and what has to be green for a production build to ship. |
| [[Changelog]] | The consolidated release history, corrected to the current site's naming and production reality. |

## How to navigate

Start wherever your question points:

- **"How do the pieces fit?"** read [[Architecture]] first, then follow its See also links.
- **"How is content published?"** read [[Content-Pipeline]].
- **"How does learning work?"** read [[Learn-Atlas-and-Course-Progression]].
- **"How do accounts and progress work?"** read [[Auth-and-User-Progress]].
- **"What is behind the admin and the catalog?"** read [[Admin-and-Course-Catalog]].
- **"How do I run it locally?"** read [[Development-Setup]] and [[Testing]].
- **"What shipped when?"** read [[Changelog]].

The diagram assets referenced by each page live under `assets/` in this wiki.

> Scope note. This wiki documents the current consolidated site. If you are looking at an
> older repository or an older wiki for the pre-merger site, it is stale and should not be
> treated as ground truth. See [[Changelog]] for the correction context.
