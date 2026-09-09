# Changelog

This is the consolidated release history for the Adroit Consulting site as it exists today:
the single Next.js application that deploys [adroit.io](https://adroit.io) from the
repository `tophersymps/adroitconsultingllc`, hosting the marketing site, the Field Notes
blog, The Atlas learning platform, and the auth/profile/admin surfaces.

History is listed newest first. Entries below are migrated from the repository README
"What's New" section and corrected to the current naming and production reality (the site
is live on adroit.io; the blog is Field Notes; the learning platform is The Atlas). For how
the current code is organized, see [[Home]] and [[Architecture]].

## Release v1.0.0 - Omni Content and Constellation Enhancement (2026-09-02)

Tagged `v1.0.0` at commit `e51bdcc` (release `Omni-Content-and-Constellation-Enhancement`,
`rel_1fd243a8`), aggregating six builds that together give every course a real structure on
The Atlas and turn each course into a constellation that ignites as you complete it. On the
content side, all six non-OmniStudio series (Salesforce System Architect Primer, Agentic AI
Implementation Path, AI at Work, and the three Hermes Consultant tracks) were raised to the
full OmniStudio bar with per-lesson questions, block-level knowledge checks, timed
cert-prep practice exams, and a uniform certificate standard; the Omni content was
regenerated so quiz answers are complete sentences with clear, unambiguous distractors, and
a follow-up cleared the remaining ellipsis-truncated central-focus answers. On the
experience side, each course renders as a connected star-outline constellation whose
lesson-stars ignite on completion, the Learn hub shows a compact constellation preview per
course card, and completed milestones (lesson, course, quiz, exam, certificate) build a
personal Chronicle with a rank that climbs from Starseed toward Celestial. A dark-mode fix
also raised the red progress fill to readable contrast, above the WCAG AA 3:1 threshold.

Deploy note: apply migrations `docs/010-constellation-foundation.sql` (and the widened
completion-events schema it introduced) via `supabase db push` before new quiz/exam/
certificate event types write to a live database; the code fails soft until then.
Auth-gated surfaces (Chronicle feed, profile full-sky rank hero, celebration overlay) need
a signed-in account; guests see locked or teaser states and no real progress data.

## Course structure + cert standards to the Omni bar (B-25/B-28) (2026-09-01)

The Atlas now gives every course a real course structure: all six non-OmniStudio series
were raised to the Omni bar with per-lesson questions, block-level knowledge checks, and
timed cert-prep practice exams, plus a uniform certificate standard. On each series page
the ALL LESSONS bar shows the true published lesson count instead of an over-claimed total.
Each series ships a set of knowledge checks (pooled, 80% required to pass) that gate a
timed cert-prep exam (a 105-minute run); the exam stays locked until every knowledge check
is passed at 80%+. The certificate page renders a clear eligibility checklist (all lessons
complete, all knowledge checks at or above 80%, exam passed at or above 72%) that unlocks
the certificate when all three are met. This was a content commit (machine-generated
question, check and exam JSON plus a generator and validator script); no production runtime
code changed.

## Fix a11y: Constellation celebration focus and Escape + FullSky rank announcements (B-18) (2026-09-01)

The B-18 accessibility fix (commit `be15975`) remediates three findings on the
constellation celebration and the profile full-sky rank ladder. The star-ignition
celebration overlay is no longer labeled as a dialog it can never behave like: it is now a
transient `role="status"` / `aria-live="polite"` region (the correct ARIA pattern for an
auto-dismissing, non-interactive overlay), and its Escape-to-dismiss handler is genuinely
wired. On the profile full-sky hero the duplicate decorative rank-name span is marked
`aria-hidden`, and the bare dot and check rank-ladder indicators carry `role="img"` with
accessible labels. Pure ARIA and presentational work; no visual or behavior change for
sighted users.

## Capture screenshots of new feature areas (2026-09-01)

Captured production screenshots of three new feature areas so the shipped functionality is
documented end to end: the "Keep learning" Post-to-Learn funnel at the bottom of a blog
post, the "More in [category]" related-posts row beneath the funnel, and the site-search
overlay in action with results grouped by Posts / Series / Lessons. All three PNGs are
genuine live captures from production; none are auth-gated and none were fabricated.

## Fix: dark-mode red progress fill contrast on SeriesProgress (2026-09-01)

The red progress fill on the course SeriesProgress track (and the matching quiz accent)
now renders at readable contrast in dark mode (commit `2723109`). The fill was previously
below the WCAG 2.1 AA 3:1 minimum for non-text contrast (1.4.11); it now uses a lighter
dark-mode red that clears the 3:1 threshold while staying on-brand. Purely presentational;
no logic, data, or API behavior changed.

## Constellations + Chronicle feature (B-18) (2026-09-01)

The Atlas now renders each course as a constellation and records a Chronicle of completed
milestones (feature commit `e18032b` plus the a11y fix `be15975`, on the completion-events
data foundation). Constellations: a new section on each series page lays out the full series
as a connected star outline so the whole path is visible at a glance, with each lesson a
star that ignites when completed; the Learn hub renders a compact constellation preview on
each course card. Chronicle and rank: completing a lesson, course, quiz, exam or certificate
appends a milestone to the Chronicle feed, and the profile shows a full-sky hero with a rank
ladder (Starseed to Celestial) drawn from completion history. Adds a new achievement API
endpoint and server-side data loaders.

## Quick-win A - Trust labels + progress affordances (B-01, B-04, B-05, B-10) (2026-09-01)

A truthfulness-and-progress pass across The Atlas (feature commit `1be2c5c`). B-01: the
series-hero content metric now reads "N lessons published" instead of a misleading "Lesson N
of M"; "N of M complete" is owned exclusively by the progress track. B-04: lesson-count
overpromises were removed and a build-time guard added so the build fails if any
description or excerpt ever over-claims the published lesson count. B-05: empty-progress
affordances are visible in light and dark modes. B-10: a pending course now renders
publicly as a coming-soon card when its access model is not `granted`; a pending-`granted`
course stays stealth-hidden from non-entitled members, and archived courses stay hidden from
non-admins.

## Post-to-Learn funnel, related posts, and site search (B-20, B-21, B-22) (2026-09-01)

Three Phase-3 content-and-conversion features shipped together (feature commit `fda74a9`).
B-20: a Keep Learning block at the bottom of every blog post maps the post's category to a
recommended Atlas series with a one-line reason, reusing the same card component the Learn
hub renders, plus a same-category related-posts row. B-21: a client-side site-search overlay
builds a grouped index over the static posts and lessons datasets (no backend), matching
title, excerpt, tags and category with diacritic folding, with an accessible live results
region and focus management. B-22: a curated 40-tag vocabulary replaces the fragmented long
tail; a guard verifies zero non-canonical tags remain.

## Slash-slug tag pages now resolve (B-22) (2026-09-01)

Tag pages for topics whose names contain a slash (UI/UX, CI/CD) used to 404 because the tag
slugifier turned the slash into a multi-segment URL that could never match the single-segment
tag route. The slugifiers now replace non-word characters with a hyphen, so UI/UX maps to
`ui-ux` and CI/CD to `ci-cd`. The sitemap derives from the same slugifiers, so it now emits
only single-segment tag slugs.

## /blog 8-card grid statically server-rendered (SSR / CWV fix) (2026-09-01)

The `/blog` eight-card post grid is now statically server-rendered, so the first page of
post titles and excerpts is present in the initial HTML instead of shipping as blank loading
skeletons. Root cause: every grid card rendered an animated skeleton whenever read-progress
was loading (true during SSR), and a search-params hook forced the whole listing tree to
render client-side during static prerender. Read-dimming and mark-as-read remain client-side
progressive enhancement after hydration.

## Quick-win B - Trust + conversion (B-03, B-09, B-07, B-11) (2026-09-01)

A trust-and-conversion pass across the public site. A wrong or moved URL no longer
dead-ends: a branded 404 page with three real CTAs replaces a bare error. The guest profile
page replaces a wall of dead sign-in strings with a locked "your sky" value demo and one
real CTA to sign in. Certificate pages for exam-less series no longer 404; an exam-less
series renders an interim "Completion Record" state instead. Both dead newsletter forms
were removed.

## Constellations data foundation (B-19) (2026-09-01)

B-19 lays the data foundation for the Constellations and Chronicle experience.
`completion_events` is widened (migration 010) to record quiz, exam and certificate
milestones in addition to lesson and course completions, with a server-derived metadata JSON
envelope and a kind index. Both write sites append events: the quiz-run route logs a quiz
event plus a passed-exam event when a cert-prep exam scores at or above 72, and the
certificate page appends exactly one idempotent certificate event when eligible. A streak
bug is fixed so the current streak is computed relative to the injected clock. A pure
TypeScript rank ladder and `deriveRank` give every learner a never-null progression level.

## SSR /blog listing + client filter island (B-08) (2026-09-01)

The `/blog` index is a server-rendered listing with a thin client filter island. The page is
a server component that resolves the posts dataset server-side and renders the first page
(featured hero, eight post cards, pagination) into the initial HTML, addressing findings
about a client-only shell hurting LCP, INP and CWV and about the large posts module riding in
the client JS bundle. The interactive controls live in a client island that hydrates on top
of the server-rendered content. Posts per page bumped from 4 to 8.

## Password-reset update route hardening: origin check + rate limit (PR #174) (2026-08-31)

The password-reset update API route now has the defense-in-depth hardening that was
committed but never shipped. Two guards run before any request body is parsed: an origin
check that rejects cross-origin requests with HTTP 403 (CSRF protection), and a per-IP
sliding-window rate limit that returns HTTP 429 (brute-force protection).

## A11y fix: focus indicators + hint-text contrast on auth forms (2026-08-31)

The password-reset flow's auth forms (forgot-password, reset-password, login) now meet WCAG
accessibility standards. Two findings were fixed: focus outlines were restored on the five
text inputs so keyboard focus shows a visible ring (WCAG 2.4.7), and hint text was raised in
contrast so helper text passes WCAG AA on white (WCAG 1.4.3). Purely presentational class
edits; no auth logic changed.

## Password Reset flow (2026-08-31)

The site has a full password-reset flow. Users request a secure, one-time reset link from
`/forgot-password` (valid for 30 minutes and enumeration-safe, so it never reveals whether
an account exists); a valid link opens the new-password form. The reset page gates
server-side before rendering markup: a guest with no valid reset session is redirected to
sign in, and expired or invalid links show an error with a "Request a new link" action and
zero password inputs.

## /reset-password no longer leaks the new-password form to guests (2026-08-31)

The password-reset new-password page is gated server-side before any markup renders.
Visitors without a valid reset session are redirected to sign in, and expired or invalid
reset links show an error instead of password fields. This closes the SSR leak where the raw
new-password form HTML was served to any unauthenticated visitor.

## Paywall panel light-mode contrast fix (2026-08-30)

The course-locked paywall now renders as a dark navy panel with readable white text in light
mode (it was white-on-light). Ships the panel rule in globals.css reusing existing design
tokens, plus a follow-up accent-label contrast fix.

---

Older pre-merger history from the original blog repository is not carried forward here; this
changelog reflects the consolidated site as it exists today. For the authoritative current
codebase, see [[Architecture]] and the pages listed on [[Home]].
