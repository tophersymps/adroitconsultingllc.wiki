# Content Pipeline

How content gets from an author's draft to a live page on [adroit.io](https://adroit.io). This wiki is for the consolidated site repository `tophersymps/adroitconsultingllc`, which deploys the merged Adroit Consulting site. Everything here is read from the live code and the Daily Planet publishing system; nothing is speculative.

## Overview

Published content lives in the repository as Markdown-with-JSX (`.mdx`) files and is turned into typed static data at build time. On every push to `main`, Vercel rebuilds and deploys production. Publishing is the job of the Daily Planet content crons, not the code PR pipeline: content is authored, mechanically verified, committed to `main`, and auto-deployed, while code changes still travel through pull requests.

The two content surfaces are:

- **Field Notes** (the blog) routes under `/blog`.
- **The Atlas** (learning and certification courses) routes under `/learn`.

The pipeline is diagrammed below and each stage is detailed in the sections that follow.

![Adroit content publishing pipeline: MDX in the repo, verify gates, build-time generation, git push to main, Vercel auto-deploy to adroit.io](assets/diagram-content-pipeline.png)

## 1. Content lives in the repo as MDX

- **Field Notes (blog articles):** one `.mdx` file per post under `content/blog/`. The file slug (minus `.mdx`) is the default URL slug unless frontmatter overrides it with `slug`.
- **The Atlas (learn lessons):** lessons are grouped into series. Each series is a directory under `content/learn/<series>/` containing one `.mdx` file per lesson plus an optional per-series `series.json` (display name, description, gradient, and the final curriculum lesson count). A new series is added by dropping a new directory; no code change is required.

Content in `content/` is real authored material. The catalog model, course status, and entitlements live in the database, not in the content files.

## 2. Build-time generation (never hand-edit the output)

The `src/data/posts.ts` and `src/data/learn.ts` files that the app imports are **generated**, not authored. `npm run prebuild` runs two Node scripts:

| Script | Reads | Writes | Notes |
|---|---|---|---|
| `scripts/build-posts.js` | `content/blog/*.mdx` frontmatter | `src/data/posts.ts` | Filters `draft` posts; sorts newest first. |
| `scripts/build-learn.js` | `content/learn/<series>/*.mdx` frontmatter + each `series.json` | `src/data/learn.ts` | Sorts lessons by lesson number ascending (ADR-105); series hubs sort by newest lesson date. |

Both files are generated (`learn.ts` carries a `GENERATED` header; `posts.ts` does not). Never hand-edit them; regenerate with `npm run prebuild`. `build-learn.js` also enforces the B-04 guard: it fails the build if any series description or lesson excerpt claims a lesson count higher than the number of published lessons.

## 3. The publish flow: content crons push to `main`

Content is published autonomously by the Daily Planet content crons, which target `main`. As of the current consolidated site there are 23 content crons in the fleet (the authoritative inventory lives in `~/.hermes/cron/jobs.json`). They include the per-series lesson writers and the blog article engine and editors. Because `main` is branch-protected for code, content pushes travel through the daily-planet GitHub App wrapper (`~/.hermes/scripts/daily-planet-push.sh`), whose ruleset bypass lets the App push content straight to `main`; direct admin pushes are rejected. Git author shows as Alpha. Vercel watches `main` and auto-deploys on every push.

## 4. The verify gates

Every piece of content is mechanically verified before it is allowed to publish. The two gates hard-fail on the writer-wide standards (Chris's rules): **no em-dashes anywhere**, and **no AI-slop**. Both are stdlib-only Python and return exit code 0 only on a clean pass.

| Gate | Applies to | Key checks (all hard fail unless noted) |
|---|---|---|
| `~/.hermes/scripts/verify-article.py` | Field Notes articles | Body word count (min 1200, warn over 2000), no em-dashes, no AI-slop tells, no raw HTML tags, no bare URLs, endnote integrity (every `[^n]` has a definition and vice versa), at least one contextual internal `/blog` link, no body H1, no leaked bold meta block. Optional `--check-links` HEADs every cited URL and fails on dead links. |
| `~/.hermes/scripts/verify-lessons.py` | The Atlas lessons | No em-dashes, no AI-slop tells, no raw `<details>/<summary>` (warn), dropped-space (glued-token) integrity scan via `verify_spacing.scan_mdx`, and a frontmatter-contract check (warn if a required field is missing). |

The spacing-integrity check in both gates catches corrupted word boundaries (for example glued tokens such as "andthe") that other checks would miss.

## 5. Frontmatter schema

Blog posts and lessons are both YAML-frontmatter MDX. Frontmatter is parsed at build time, so every field the site displays must be present and spelled exactly.

### Field Notes (blog) frontmatter

| Field | Type | Notes |
|---|---|---|
| `title` | string | Post title. |
| `slug` | string | URL slug; defaults to the file name. |
| `excerpt` | string | One-line summary used in listings and SEO. |
| `category` | string | Topic label; the site buckets categories into Field Notes (see Categories below). |
| `categoryColor` | string | Color token key used for the category tint. |
| `categoryGradient` | string | Tailwind gradient classes for the accent. |
| `date` | string | Human-readable `Month DD, YYYY` publish date. |
| `featured` | boolean | Optional; flags the featured hero post. |
| `author` | string | Defaults to Adroit Consulting. |
| `authorInitials` | string | Defaults to AC. |
| `readTime` | string | Defaults to "5 min read". |
| `tags` | string list | Canonical tags (see the 40-tag vocabulary in `src/lib/tag-vocab.ts`). |
| `bannerImage` | string | Optional banner asset path. |
| `status` | string | Optional `draft` value; anything else is treated as published. |

### The Atlas (lesson) frontmatter

| Field | Type | Notes |
|---|---|---|
| `title` | string | Lesson title, conventionally "Lesson N: ...". |
| `slug` | string | URL slug; defaults to the file name. |
| `series` | string | Series slug this lesson belongs to. |
| `lesson` | integer | Lesson number within the series; drives syllabus order and progression. |
| `excerpt` | string | One-line summary. |
| `date` | string | `Month DD, YYYY`. |
| `author` | string | Defaults to Adroit Consulting. |
| `readTime` | string | Defaults to "5 min read". |
| `tags` | string list | Canonical tags. |
| `status` | string | Optional `draft` value. |

## 6. Categories and series

Content is organized in two ways on the live site, and the naming reflects the current consolidated branding.

- **Field Notes categories:** blog posts carry a `category`. The Field Notes listing and `/blog/categories` group posts under topic cards keyed by `categoryColor` (`sf`, `react`, `ai`, `mkt`, `ux`, `pm`), defined in `src/app/blog/categories/page.tsx`.
- **The Atlas series:** the seven learning tracks live under `content/learn/<series>/`. Course status and launch gating live in the database catalog (`catalog_sections`, `catalog_groups`, `courses`); `series.json` is display-only.

### The Atlas series (source: `content/learn/*/series.json`)

| Series slug | Directory | Display name | Group | Subgroup | Curriculum lessons | Status |
|---|---|---|---|---|---|---|
| `salesforce-architect` | `content/learn/salesforce-architect/` | Salesforce System Architect Primer | Certifications | System Architect | 90 | Live |
| `agentic-ai` | `content/learn/agentic-ai/` | Agentic AI Implementation Path | Certifications | Agentic AI | 90 | Live |
| `omni-studio-cert` | `content/learn/omni-studio-cert/` | OmniStudio Developer Certification | Salesforce Certifications | Developer | 46 | Live |
| `ai-at-work` | `content/learn/ai-at-work/` | AI at Work | Tracks | Productivity | 30 | Live |
| `hermes-consultant` | `content/learn/hermes-consultant/` | Hermes Agent Consultant | Tracks | Hermes Consultant | 30 | Live |
| `hermes-consultant-intermediate` | `content/learn/hermes-consultant-intermediate/` | Hermes Agent Consultant Intermediate | Tracks | Hermes Consultant | 25 | Live |
| `hermes-consultant-advanced` | `content/learn/hermes-consultant-advanced/` | Hermes Agent Consultant Advanced | Tracks | Hermes Consultant | 20 | Live |

"Curriculum lessons" is the final planned count declared in each `series.json` and mirrored in the scheduler source of truth. The number of lessons currently published grows daily as the lesson crons land new content, so a series page may show a lower published count than its final curriculum size.
