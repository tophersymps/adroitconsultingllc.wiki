# Admin and course catalog

## Done when

This page documents the internal `/admin` management surfaces and the database
course-catalog model that powers them and the public Learn hub. It covers the
admin routes and their guard, the catalog tables and columns, the `status` vs
`access_model` distinction, the unified catalog builder and the slim card
projection sent to the public hub. Every route, table and column below was read
from `src/app/admin/`, `src/lib/`, `supabase/migrations/` and `docs/` in the
consolidated repo on `origin/main`.

## Admin surfaces

Everything under `/admin` is a gated management surface. The layout
(`src/app/admin/layout.tsx`) is a server-side role guard: it calls
`requireAdminPage()` (`src/lib/admin.ts`) and returns a 404 for anyone who is not
an admin in `user_roles`, so the shell is never rendered for non-admins. The
layout is `force-dynamic` so the role gate evaluates per request, and sets
`robots: noindex` (the top-level `robots.ts` also disallows `/admin/`). Hiding
the nav is never the only guard: every admin API route calls `requireAdminApi()`
first and rejects non-admins with a 403, and every admin mutation writes an
`admin_audit_log` row.

| Route | Purpose |
|---|---|
| `/admin` | Access overview. Pending-needs-launch banner, access-gap callout, effective-access coverage (the honest five-state matrix), subscriber pulse (empty state: "billing on hold" until Stripe ships), entitlements per course, recent admin activity. Read-only. |
| `/admin/courses` | Course management. Client table fed by `GET /api/admin/courses`; edits status and `access_model` per course via `PATCH /api/admin/courses/[slug]`. Pending rows get a two-step `LaunchDialog` (preview + confirm) and an "Edit profile" `CourseProfileDialog`. |
| `/admin/offers` | Offers/coupons placeholder. Honest empty state; billing is design-time only (no Stripe, no schema). |
| `/admin/users` | Person-first roster and access panel: role, subscription, and entitlements per user. |
| `/admin/analytics` | Per-course completion analytics from `/api/admin/analytics` (progress + quiz tables). No chart library; CSS bars plus one inline SVG sparkline, with an on-track / in-progress / grey signal pill. |
| `/admin/audit` | Read-only `admin_audit_log` with filters (action type + acting user) and CSV export. |
| `/admin/access/courses` | Course-first access roster (which users hold access to which course). |

Admin identity is derived from the `user_roles` table (migration 008): a `user_roles`
row with `role = 'admin'`. No row means member. Reads and writes inside the admin
backend use the service client (`getSupabaseServiceClient()`, which carries
`BYPASSRLS`) only after the admin gate passes, never to resolve who the current
user is.

## The DB course catalog

The catalog is Postgres-backed so it can change at runtime without a deploy.
Four tables (plus prerequisites) hold everything that decides what is launchable
and who may read it. Content bodies stay in `content/learn/`; the DB never stores
them.

| Table | Migration | Role |
|---|---|---|
| `courses` | 008, 009 | One row per course, keyed by `series_slug` to the content directory. Carries lifecycle, access model and the org/profile fields. No row for a series means "not launched". |
| `catalog_sections` | 009 | Top-level Learn sections (Certifications, Tracks, Learning Paths). One row per section; no code change to add one. |
| `catalog_groups` | 009 | A vendor/family group under a section (Salesforce Certifications, Hermes Consultant Track, a future AWS Certifications). One row per group. |
| `course_prerequisites` | 009 | Structured "this course requires course X" self-referencing join on `courses`; drives the outline prerequisites section and later unlock gating. |

`status` and `access_model` are two independent columns on `courses`, and they
answer two different questions.

- **`status` is the launch gate.** `pending`, `live` or `archived`. A non-live
  course is not publicly reachable: `pending` may render a coming-soon
  placeholder (except a pending-`granted` course, which is stealth-hidden),
  `archived` stays hidden from non-admins.
- **`access_model` governs visibility and read access once live.** `free`,
  `subscription`, `one-time`, `sub-or-one-time` or `granted`. `free` is public
  (guests included). `granted` is stealth invite-only: the course is hidden from
  the public catalog and gated for anyone who does not hold a matching granted
  entitlement in `user_entitlements`.

## Course catalog columns: what each decides

The `courses` row is the single source of truth that the access seam, the hub
and the admin panel all read. `series.json` in `content/learn/` keeps only the
display name, description and gradient after migration 009; everything else moved
to the DB.

| Column | Decides |
|---|---|
| `series_slug` | Which `content/learn/<series>` directory this row governs. Unique join key. |
| `title` | Display title in the catalog and admin. |
| `status` | Launch gate (`pending` / `live` / `archived`). Controls public reachability. |
| `access_model` | Visibility + read access once live (`free` / `subscription` / `one-time` / `sub-or-one-time` / `granted`). |
| `price_cents` | Price for one-time access. |
| `launched_at` | When the course went live. |
| `section_id` | FK to `catalog_sections`; the top-level section (Certifications / Tracks / Learning Paths). |
| `group_id` | FK to `catalog_groups`; the family/vendor group under the section. |
| `track` | Track slug this course belongs to, or NULL for a standalone course. |
| `level` | Level within a track (1 / 2 / 3), NULL for standalone. |
| `sort_order` | Order within group/track. Together with `track` and `level`, derives the next-course seam. |
| `difficulty` | `Beginner` / `Intermediate` / `Advanced`. |
| `recommended_background`, `audience` | Course-profile prose shown on the outline. |
| `learning_outcomes` | JSON array of outcomes. |
| `course_tags` | Course-level tags, distinct from per-lesson tags. |

`user_entitlements` (migration 008) is where access grants live: `source` is
`granted` or `one-time`, and revoke is a soft delete (`revoked_at` set, row kept
for audit history). `subscriptions` (migration 008) is read-only this build; a
future Stripe webhook writes it.

## The unified catalog builder

`src/lib/catalog.ts` is the one place a `CatalogCourse` is built (ADR-210). It
merges DB-derived org/access (`courses` + `catalog_sections` + `catalog_groups` +
`course_prerequisites`) with content-derived display (`series.json`
name/description/gradient and lesson counts), so every surface shares the same
joined model and there is no drift between DB org fields and content display
fields.

- `getCatalogForUserV2(userId)` composes the access seam (`accessSeam.getCatalogForUser`)
  with the catalog org rows and returns the visible `CatalogCourse[]` plus an
  admin flag.
- `buildCatalogCourse` resolves the section/group, prerequisites, next-course
  (`getNextCourse`, derived from track/level/sort_order per ADR-212) and the
  content display into one object.
- `getNextCourse` and `prerequisitesMet` are pure, unit-testable helpers with no
  DB dependency.

## LearnCardSeries: the slim public projection

The public Learn hub (`/learn`) does not receive the full `CatalogCourse`. The
server converts it with `toLearnHubCards()` (`src/lib/catalog.ts`) into a
`LearnCardSeries` projection that ships only card-render fields plus the
DB-derived org (section, group, track, level, difficulty, canAccess).
Per-lesson metadata never crosses into the client bundle. Lesson slugs are only
included when the caller is signed in (`includeLessonSlugs`), which the hub page
sets from its server-resolved `CardGateState`.

The hub page (`src/app/learn/page.tsx`) then buckets the cards purely from the
DB org rows (`catalog_sections` / `catalog_groups` in sort order) with a client
search/filter over the slim projection. If the DB is unreachable the hub renders
an empty-but-graceful state; per-course pages still enforce the seam.

## Migration SQL and how it is applied

The catalog and constellation schema is defined in migration SQL. The same files
live in two places that are kept identical: `docs/009-learn-catalog.sql` and
`docs/010-constellation-foundation.sql` mirror
`supabase/migrations/009_learn_catalog.sql` and `010_constellation_foundation.sql`
exactly. Both are applied to the remote database with `supabase db push` on the
release branch, then verified with `npx supabase db lint` and a migration-diff
check (as noted in the migration 009 implementer notes). The catalog RLS model is
defense-in-depth: sections, groups and prerequisites are public-select with
admin-only writes, `courses` rides the live-public / admin-write policies, and
every admin mutation appends an `admin_audit_log` row.

## See also

- [[Architecture]] - how the catalog and admin fit into the whole codebase
- [[Learn-Atlas-and-Course-Progression]] - the seven series and the `access_model` seam in action
- [[Auth-and-User-Progress]] - the progress stores and the `user_roles` admin gate
