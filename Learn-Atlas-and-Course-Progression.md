# The Atlas: Learn and course progression

## Done when

This page documents The Atlas, the learning platform served at `/learn` on adroit.io (in
the nav as The Atlas; route group `src/app/learn/`). It describes the seven content series
in the curriculum, how each course is drawn as a star constellation, and the
server-authoritative progression from lesson to knowledge check to timed exam to
certificate. All series names, lesson counts, checks, exam thresholds and figure
assignments below were read from `content/learn/`, `src/data/learn.ts`, `src/lib/*` and
the Supabase migrations in the consolidated repo on `origin/main`.

The progression rules are not per-page prose - they are constants and pure functions in
`src/lib/certificate.ts` and friends, shared by the exam gate, the certificate page and
the admin readiness check, so the UI can never show a state the server would reject.

## What The Atlas is

The Atlas is the learning arm of adroit.io: structured, sequence-aware courses on
Salesforce architecture and agentic AI implementation. A course is a series of lessons
(authors drop a folder under `content/learn/<series>/`; adding a new series needs no code
change). Each course renders as a 2D star constellation, and a learner's progress is the
course's constellation lighting up. Progression past the lessons is gated by timed,
server-graded assessments, and finishing a course earns a printable certificate and,
across the profile, feeds a Chronicle and a rank ladder.

A course only appears publicly once it has a row in the DB `courses` table with
`status = 'live'` and a title and at least one published lesson (the admin readiness gate,
`src/lib/course-readiness.ts`). Content bodies live in `content/`, while launch status and
access live in Postgres (migrations 008/009), resolved at request time by the server-side
access seam.

## The seven series

Seven course directories exist under `content/learn/`. Their display metadata (name,
gradient, planned lesson count) comes from each `series.json`; their org home (section,
group, track, level, difficulty) comes from the DB catalog via migration 009.

| Series (dir slug) | Course name (series.json) | Curriculum | Group / level |
|---|---|---|---|
| `salesforce-architect` | Salesforce System Architect Primer | 90 planned | Certifications > Salesforce Certifications |
| `agentic-ai` | Agentic AI Implementation Path | 90 planned | Learning Paths |
| `omni-studio-cert` | OmniStudio Developer Certification | 46 planned | Certifications > Salesforce Certifications |
| `hermes-consultant` | Hermes Agent Consultant | 30 planned | Tracks > Hermes Consultant Track, level 1 |
| `hermes-consultant-intermediate` | Hermes Agent Consultant - Intermediate | 25 planned | Tracks > Hermes Consultant Track, level 2 |
| `hermes-consultant-advanced` | Hermes Agent Consultant - Advanced | 20 planned | Tracks > Hermes Consultant Track, level 3 |
| `ai-at-work` | AI at Work | 30 planned | Learning Paths |

The Hermes Consultant levels are linked by DB `course_prerequisites` rows (level 2 requires
level 1; level 3 requires level 2), and the next-course seam is derived from track, level
and sort order in code (`src/lib/catalog.ts`), not a table.

## Each course is a constellation

A course is drawn as a star chart sized to the course's **planned** lesson count
(`curriculumLessons` from `series.json`), never the count published so far - so the figure
does not reshuffle every time a lesson ships. Assignment is by size but pinned for the real
courses, so the course page and the profile sky always agree. The pins live in
`src/components/Constellations/chart/figure-assignment.ts` (`FIGURE_PINS`); the star data
itself (real J2000 positions and magnitudes) lives in `figure-catalog.ts`.

| Series slug | Constellation it draws (pin) |
|---|---|
| `salesforce-architect` | Centaurus |
| `agentic-ai` | Cetus |
| `omni-studio-cert` | Hydra |
| `hermes-consultant` | Hercules |
| `hermes-consultant-intermediate` | Draco |
| `hermes-consultant-advanced` | Eridanus |
| `ai-at-work` | Virgo |

Rendering is SVG, not WebGL: `SeriesStarChart` (the on-course tracker at
`/learn/[series]`) and `StarChart` are plain SVG components, so there is no WebGL gate and
no 2D fallback to keep in step. On the profile, `FullSkySection` draws the whole-sky set of
a learner's courses.

## The lesson-to-certificate path

### 1. Complete lessons; each star lights

A lesson maps to a star (or, in courses with more lessons than the figure has stars, a
small round-robin group). Marking a lesson complete writes a `lesson_completion` row (the
current-state store) and appends a `lesson` event to `completion_events`. The star for that
lesson ignites. Guests and not-entitled members see locked/teaser states instead; the
lesson completion API gates the write against the access seam
(`src/lib/access-gate.ts`).

### 2. Pass every knowledge check at >= 80%

Every five lessons there is a pooled knowledge check under
`content/learn/<series>/checks/check-N.json`. A check is server-graded: the server recomputes
correctness from the canonical quiz JSON and stores per-question graded rows in
`quiz_attempt` (never trusting the client). The learner's best score per check must reach
**80%** (`CERT_CHECK_PASS_PCT` in `src/lib/certificate.ts`) before the exam unlocks.

### 3. Pass the timed cert-prep exam at >= 72%

Once every knowledge check for the series is at or above 80%, the timed cert-prep exam
(`content/learn/<series>/exam.json`) unlocks. The exam is a 105-minute, auto-submit,
single-batch submission graded fully server-side in `POST /api/progress/quiz/batch`. Pass
threshold is **72%** (`CERT_EXAM_PASS_PCT`). The graded `quiz_attempt` rows are the single
authority for a pass; the client-writable `quiz_run` history is never trusted for a pass
decision.

A passing exam **completes the course** even if individual lessons were never all marked
complete (the exam fast-track). `completeLessonServer({ viaExamPass: true })`
(`src/lib/progress-complete.ts`) appends the durable `course` completion event and lights
the constellation crown without writing per-lesson rows, so the learner can revisit
individual lessons while the course itself reads complete.

### 4. Earn the certificate

The certificate page (`/learn/[series]/certificate`) is printable once the learner has
completed every lesson in the course's planned set **and** the exam is passed at >= 72%
(and, by extension, all checks passed, enforced as defense-in-depth). Eligibility is
derived on demand - there is no certificates table. Issuing appends one idempotent
`certificate` event to `completion_events`.

### Course-progression diagram

![The Atlas course progression](assets/diagram-learn-progression.png)

## Thresholds and authority table

| Gate | Condition | Constant / source |
|---|---|---|
| Knowledge check pass | best score >= 80% | `CERT_CHECK_PASS_PCT` (src/lib/certificate.ts) |
| Exam unlock | every check best score >= 80% | `areAllChecksPassed`, exam page gate |
| Exam pass | score >= 72% | `CERT_EXAM_PASS_PCT`, batch route |
| Course complete (normal) | every lesson in series complete | last-lesson write appends a `course` event |
| Course complete (fast-track) | exam passed (>= 72%) regardless of lesson state | `viaExamPass` path in progress-complete.ts |
| Certificate | all planned lessons complete AND exam >= 72% (checks implied) | `buildCertificateEligibility` |
| Exam length | 105 minutes, auto-submit, 60s grace | `EXAM_MINUTES` in ExamWidget and the batch route |

## Server-authoritative writes

Two principles keep the progression honest:

- Passes are derived, never reported. Check and exam scores come from the graded
  `quiz_attempt` rows via `scoreQuizAttemptRows`, which refuses a partial attempt set (a
  client that answers only the questions it knows cannot derive 100% of an inflated
  denominator).
- Milestone writes are server-only. `quiz_attempt`, `quiz_run` and `completion_events` are
  server-write-only after migrations 006 and 012 (client INSERT revoked, service-role
  client is the only writer). A raw client can read its own rows but cannot forge a pass,
  a completion, a streak or a rank.

## Chronicle, streaks and the rank ladder

The append-only `completion_events` log is the timeline that powers the profile's
Chronicle, streaks and rank. `deriveProgress` (`src/lib/completion.ts`) derives distinct
lessons completed, courses completed, tracks completed, current and longest streaks and
time-to-complete purely from the log (no denormalized counters), and `deriveRank`
(`src/shared/rank-ladder.ts`) maps counts to a band. The full sky and Chronicle render on
the profile (`/profile`, via `FullSkySection` and `ChronicleFeed`).

| Rank | Lessons required | Courses required |
|---|---|---|
| Starseed | 0 | 0 |
| Wayfarer | 5 | 0 |
| Explorer | 20 | 2 |
| Polestar | 50 | 4 |
| Celestial | 100 | 8 |

## The access_model seam

Access to a course is governed by two independent fields on its `courses` row (migration
008), resolved by the server-side access seam in `src/lib/access.ts`:

- **status** - `pending`, `live` or `archived`. This is the launch gate. Non-live courses
  are not publicly reachable (a `pending` course may show a coming-soon placeholder; an
  `archived` one stays hidden from members).
- **access_model** - `free`, `subscription`, `one-time`, `sub-or-one-time` or **`granted`**.
  This governs visibility and read access once live. `free` is public (guests included).
  `granted` is stealth invite-only: the course is hidden from the public catalog and
  paywalled/not-launched for anyone who does not hold a matching granted entitlement
  (`user_entitlements`, `source='granted'`). Subscription and one-time map to
  entitlements and subscription rows.

The access seam (`decideCourseAccess`) is the authoritative gate on every surface; RLS is
defense-in-depth so a raw client can never read non-live courses, others' entitlements or
the audit log.

## See also

- [[Architecture]] - how The Atlas fits into the whole codebase
- [[Auth-and-User-Progress]] - the progress stores and the profile in detail
- [[Admin-and-Course-Catalog]] - the catalog model, status vs access_model, and the admin launch gate
