# Auth and user progress: accounts, sessions and the progress stores

## Done when

This page documents how adroit.io handles accounts and learner progress: Supabase
authentication with an HttpOnly session cookie, how every gated surface decides
who the current user is, the four progress data stores and which one is
authoritative for each claim, and the learner profile where progress becomes a
full-sky constellation, a Chronicle feed and a rank. Every store, table and
component below was read from `src/lib/`, `src/app/`, `src/components/` and the
Supabase migrations in the consolidated repo on `origin/main`.

The recurring theme is trust boundaries. A learner never tells the server "I
passed". Passes and milestones are written by the server into stores the client
cannot forge, then derived back out for display.

## How sign-in works: Supabase + an HttpOnly session

Authentication is Supabase Auth. There is no client-held auth token in the app;
the session lives in an **HttpOnly cookie** that is written and read server-side
only, through the SSR Supabase client in `src/lib/supabase/server.ts`
(`getSupabaseServerClient()`), built with `@supabase/ssr` over `next/headers`
cookies.

The auth routes under `src/app/api/auth/` are the only writers of that cookie:

| Route | Action |
|---|---|
| `POST /api/auth/login` | Email/password sign in **or** sign up. Uses the SSR client so the session cookie is written server-side. Applies `checkOrigin()` (CSRF) and a per-IP rate limit before parsing, and returns a fixed generic error on failure so sign-in never leaks whether an email exists. |
| `POST /api/auth/logout` | Clears the session cookie. |
| `GET /api/auth/session` | Resolves the current user from the cookie (`{ user: { id, email, isAdmin } | null }`). `isAdmin` is derived server-side from `user_roles`; non-admins always get `false`. No token ever leaves the server. |
| `POST /api/auth/resend-confirmation` | Re-sends the signup confirmation email. |
| `POST /api/auth/reset-password/request` / `update` | Forgot / reset password flow. |

Because the cookie is HttpOnly, the browser JavaScript cannot read it; every
surface re-resolves the user server-side on each request.

## Who is the current user: server-side session resolution

Every gated surface resolves the current user from the request's HttpOnly cookie
using `getSupabaseServerClient()` and `supabase.auth.getUser()`. Two helpers
centralise this:

- `getAccessUserId()` in `src/lib/access.ts` returns the signed-in user id from
  the cookie, or `null` for a guest. Server components and routes call this
  before running the access seam so the id always matches the RLS-scoped cookie
  user.
- The Learn hub (`src/app/learn/page.tsx`) resolves a coarse
  `CardGateState` (`src/shared/contracts-account.ts`) from the same source:

  | `CardGateState` | Meaning |
  |---|---|
  | `guest-locked` | No user on the cookie. Cards render non-clickable with a sign-in CTA. |
  | `signed-in` | A user is present. Cards become clickable and per-course progress resolves. |

  `CardGateState` defaults to `guest-locked` and only flips to `signed-in` when
  `getUser()` returns a user, so a session error can never accidentally unlock
  guest content.

## The progress stores: who writes, what is trusted for

The interactive layer is backed by four learner-progress tables plus a profile
table, all created in the Supabase migrations. They differ sharply in write
authority and in what they are allowed to prove.

| Store | Migration | Writes by | Trusted for | Purpose |
|---|---|---|---|---|
| `lesson_completion` | 001 | owner through the server route (`POST /api/progress/lesson`, RLS owner-scoped) | current lesson state | Which lessons are complete right now. The mutable "lighting source": it lights constellation stars and is shared by the course tracker and the profile sky. One row per (user, lesson). |
| `completion_events` | 009, 010, 011, 012 | server only (service client, `BYPASSRLS`) | streaks, rank, Chronicle, time-to-complete | Append-only milestone log: one row per `lesson` / `course` / `quiz` / `exam` / `certificate` (and `article`) event. Migration 012 removed the client INSERT path entirely. Streaks, rank and time-to-complete are derived from this log in code, never stored. |
| `quiz_run` | 004, 006 | server only since migration 006 | stats display | One row per completed quiz/exam run (correct / total / score / completed_at) so best-score and attempt count can be read back across devices. The client keeps its own `localStorage` copy for immediate display (ADR-004). Never trusted for a pass decision. |
| `quiz_attempt` | 001, 002, 006 | server only | the single authority for a check or exam pass | One row per graded question. The server recomputes correctness from the canonical quiz JSON and stores the graded rows. Exam unlock, certificate eligibility and every pass derive from these rows, never from client data. |
| `read_progress` | 001 | owner through `POST /api/progress/read` | read tracking | Which blog posts and lessons a user has read. Feeds blog-read "article" completion events. |
| `user_profiles` | 005, 007 | owner (lazily upserted on first read) | identity | `display_name`, `username`, `theme_pref` (`system` / `light` / `dark`). No row exists at signup; it is created on first profile read/API call. |

## Current state vs the history log

Two of the stores above are easy to confuse because they both track completion.
They are deliberately different shapes:

- **`lesson_completion` is the current-state store.** It holds what is complete
  *right now*, is mutable, and is what the constellation lighting reads. If a
  row is removed the star goes dark. It is the single current-state source shared
  by the course tracker and the profile sky.
- **`completion_events` is the immutable history log.** Once appended, a row is
  never updated or deleted (no UPDATE/DELETE policies exist anywhere; migration
  012 made it server-write-only). Streaks, the rank ladder and the Chronicle are
  all *derived* from it in `deriveProgress()` (`src/lib/completion.ts`), so they
  can be recomputed at any time from the log instead of tracking drifting
  counters.

Writing a completion goes through one helper, `completeLessonServer()`
(`src/lib/progress-complete.ts`): it writes the `lesson_completion` current-state
row (unless the exam fast-track path is used) and appends the durable event to
`completion_events`. The exam fast-track completes a course via a passing exam
without writing per-lesson rows, so a learner can revisit individual lessons
while the course itself reads complete.

## Passes are server-graded, never reported

The two quiz stores draw the clearest trust line:

- **`quiz_run` is never trusted for a pass.** It records that a run happened and
  shows stats. Migration 006 made it server-write-only, but even its score column
  is informational only.
- **`quiz_attempt` is the single authority.** The server grades each answer
  against the canonical quiz JSON and stores the graded rows. `scoreQuizAttemptRows`
  (`src/lib/quiz.ts`) computes a score and *refuses a partial attempt set*: a
  client that answers only the questions it knows cannot derive 100% of an
  inflated denominator. Exam unlock (every knowledge check at or above the 80%
  gate) and the certificate (all lessons complete plus exam at or above the 72%
  gate) both read these server-graded rows. See the Atlas page for the threshold
  constants.

The write path runs only inside the server API routes (`src/app/api/progress/*`),
which gate every call through `src/lib/access-gate.ts`
(`denySeriesNotAccessible` / `denyQuizNotAccessible` / `denyLessonNotAccessible`)
so a user cannot grade, complete or read gated content they are not entitled to.
Any DB error denies (500); the gate never silently grants.

## The learner profile

`/profile` (`src/app/profile/page.tsx`, a force-dynamic server component) turns
progress into the visual "profile sky":

- **Full-sky constellation hero.** `FullSkySection`
  (`src/components/Constellations/FullSkySection.tsx`) draws every course the
  learner has, each as its star constellation, lit by `lesson_completion`.
  `loadProfileSky()` (`src/lib/sky-server.ts`) feeds it completion events, rank,
  streaks and stats.
- **Chronicle feed.** `ChronicleFeed` (`src/components/Constellations/ChronicleFeed.tsx`)
  renders one line per `completion_events` row, newest first: certificate rows use
  the red-star glyph, lesson/quiz/exam rows the emerald record dot, with a mono
  score suffix for quiz/exam.
- **Rank ladder.** `deriveRank` (`src/shared/rank-ladder.ts`) maps distinct
  lessons and courses completed to a band, Starseed up to Celestial. The ladder
  lives only in code (ADR-214); there is no rank table.

| Rank | Lessons required | Courses required |
|---|---|---|
| Starseed | 0 | 0 |
| Wayfarer | 5 | 0 |
| Explorer | 20 | 2 |
| Polestar | 50 | 4 |
| Celestial | 100 | 8 |

The identity card shows name, username and email (editable via `ProfileForm`),
the password change entry is marked as a stub, and `CertificateSection` lists
derived certificates (eligibility is computed on demand; there is no certificates
table).

## What guests see vs signed-in

Auth gating is per surface. Guests are never met with a dead wall; each gated
surface shows an honest teaser or locked state with a single real sign-in CTA
(`/login?next=<return-path>`, with the `next` value sanitised to an internal
relative path).

| Surface | Guest | Signed-in |
|---|---|---|
| `/learn` hub | Guest-locked cards (`CardGateState = "guest-locked"`): non-clickable, sign-in CTA. Catalog projection carries no per-lesson metadata. | Clickable cards; per-course progress and "continue learning" resolve. |
| `/learn/[series]`, lesson, check, exam, certificate | Locked/teaser states; content is not served. Not-launched courses return 404. | Access resolved by the server seam (`decideCourseAccess`); passes must be earned. |
| `/profile` | `LockedSkyTeaser` (`src/components/Constellations/LockedSkyTeaser.tsx`): a dark sky with faint unborn stars and one CTA to `/login?next=/profile`. No redirect wall. | Full-sky hero, Chronicle, rank, certificates. |
| `/settings` | Redirected to sign in. | Account settings. |
| `/admin/*` | 404 (the layout guard never renders the shell for non-admins). | Rendered only when `user_roles.role = 'admin'`; every API route re-checks the role. |
| Blog, marketing, RSS | Fully public and read-only. | Same (read progress is tracked only when signed in). |

The coarse gate decides card interactivity; the fine-grained server seam
(`src/lib/access.ts`) and the RLS-scoped cookie decide what content is actually
served. RLS is defense-in-depth on top of the server seam, so a raw client can
never read another user's progress or forge a completion, streak or rank.

## See also

- [[Architecture]] - how the interactive layer fits into the whole codebase
- [[Learn-Atlas-and-Course-Progression]] - the progression rules, thresholds and rank ladder
- [[Admin-and-Course-Catalog]] - the admin surfaces and the catalog model
