# Testing

The consolidated Adroit site runs a Vitest suite, build-time generation scripts, and pre-publish verification gates. A full production build ships only when the whole audit chain is green: lint, tests, and the mechanical content gates. All counts below are read from the live repo on `main`.

## The Vitest suite

The unit and component suite is Vitest with a jsdom environment. Configuration lives in `vitest.config.mts` (React plugin, `@` alias to `src/`, setup file `vitest.setup.ts` that extends expect with jest-dom matchers). Tests are colocated with source as `*.test.ts` / `*.test.tsx` under `src/`.

Run it:

```bash
npm test          # vitest run, single pass
npm run test:watch
```

**Current suite size:** as of the current `main`, the suite is 88 test files and 671 passing tests. Run `npm test` to confirm the number before quoting it, because the content crons add tests as features land.

## The generated-data staleness pitfall

Several tests read the generated datasets `src/data/learn.ts` and `src/data/posts.ts` (or assert on counts derived from published content). Those files are produced by `npm run prebuild` from the MDX under `content/`. The pitfall is staleness: if you change content (a lesson lands, a series grows, a post is added) but do not regenerate, tests that read the old generated arrays can assert against stale counts and fail, or worse, pass against a figure that no longer matches the content.

The rule when content changes: **regenerate first, then update expectations.**

```bash
npm run prebuild      # 1. regenerate src/data/*.ts from content/
npm test              # 2. run the suite against fresh data
```

A specific guard worth knowing is `src/lib/learn-curriculum.test.ts`. It reads the real `content/learn/*/series.json` files (never the generated `learn.ts`, so the source of truth is what is checked) and asserts that every series declares a `curriculumLessons` number, that the declaration is at least the highest published lesson number, and that it matches the scheduler's documented final count in `SCHEDULER_FINAL_COUNTS`. The purpose is to stop a course's constellation from reshuffling daily as new lessons ship. If a course's curriculum grows, you must update `series.json`, the scheduler, and the `SCHEDULER_FINAL_COUNTS` map in lockstep.

## Build-time generation and content scripts

| Script | Role |
|---|---|
| `scripts/build-posts.js` | Reads `content/blog/*.mdx` frontmatter, writes `src/data/posts.ts`. |
| `scripts/build-learn.js` | Reads `content/learn/<series>/` + each `series.json`, writes `src/data/learn.ts`; enforces the B-04 lesson-count guard (fails the build if a series/excerpt overclaims its published lesson count). |
| `verify-article.py` (in `~/.hermes/scripts/`) | Pre-publish gate for Field Notes articles: no em-dashes, no AI-slop, endnote integrity, internal `/blog` link required, no body H1. Optional `--check-links` fails on dead cited URLs. |
| `verify-lessons.py` (in `~/.hermes/scripts/`) | Pre-publish gate for The Atlas lessons: no em-dashes, no AI-slop, frontmatter contract, dropped-space integrity scan. |

## What ships

Every build ships with the full audit chain green. In practice this means:

- **Lint passes:** `npm run lint` (ESLint).
- **Build passes:** `npm run build` runs prebuild then `next build`; the B-04 guard in `build-learn.js` fails the build if any content overclaims its lesson count.
- **Tests pass:** the Vitest suite is green.
- **Content gates pass:** authored content that flows through the Daily Planet pipeline is run against `verify-article.py` / `verify-lessons.py` before it is pushed to `main`.

Code changes still travel through pull requests (with CI running `lint-test-build`); content publishes to `main` through the daily-planet App bypass after passing the mechanical gates.
