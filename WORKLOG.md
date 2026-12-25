# WORKLOG.md

Persistent project history. Append entries; do not edit past entries. Most
entries mark a version milestone (`## vX.X.X — Title`); a session that doesn't
ship a version bump still gets an entry, at the end, headed by date + title
instead (e.g. `## 2026-09-09 — Title (no version bump)`).

---

## v0.1.0 — Repository Initialization

**Date:** 2026-09-08

### Changes

- Added cross-session agent infrastructure: HANDOFF.md, WORKLOG.md, AGENTS.md,
  CLAUDE.md.
- Confirmed GitHub repo (`dkdev24/siteready`, private) and `.gitignore` were
  already correctly set up from prior work (v0.4 initial commit through v1.0.0).

### Status

Project management documents now in place; engine itself is already at v1.0
(see README.md / git history for engine milestones prior to this doc-tracking
system).

---

## v0.2.0 — SKILL.md + User-Level Skill Install

**Date:** 2026-09-08

### Changes

- Added `SKILL.md` (repo root) so siteready can be driven as a Claude Code skill:
  a command decision table (scan vs. enhance vs. rescan vs. diff-report vs. loop),
  the `enhance`-needs-a-local-checkout precondition, the never-commit/never-overwrite
  safety rules, and pointers to README/CONTRIBUTING/AGENTS for depth.
- Added a "Standing Development Rules" section to AGENTS.md (npx-runner.js
  requirement, pinned scanner CLI versions, non-zero-exit-is-expected behavior,
  additive-plugin contract, cross-platform gotchas) sourced from README.md and
  siteready-plan.md.
- Sanity-checked SKILL.md with 3 fresh subagents against realistic prompts;
  fixed one real gap (distinguishing "failed to fetch" from a genuine low score)
  and one correctness bug (commands assumed cwd = siteready repo, which breaks
  once installed at user level — fixed to use `<skill-dir>` for the CLI
  entrypoint with cwd-relative path arguments).
- Installed the skill at user level: `~/.claude/skills/siteready` symlinked to
  this repo, so it's available across all projects, not just this one.
- `siteready-plan.md` updated (update 10) to record the SKILL.md work.

### Status

siteready is now usable both as a plain CLI and as an installed Claude Code
skill triggerable from any project. Not yet verified against a real external
website project end-to-end (only sanity-checked via subagents) — see
HANDOFF.md Next Actions.

---

## v0.3.0 — First Real-World Dogfood: docs.doverunner.com

**Date:** 2026-09-08

### Changes

- Ran the full `scan` → `enhance` → manual fixes → `rescan` loop against a
  live production site (`docs.doverunner.com`, Astro+Starlight+Cloudflare
  Pages) for the first time — previously only exercised against the
  synthetic `examples/astro-starlight-cf-pages` fixture and subagent
  sanity-checks.
- `enhance .` correctly detected the stack, added the one fixer output the
  target was missing (`functions/_middleware.js`), and correctly skipped
  everything it already had without overwriting.
- Identified three `is-agentic` checks with no fixer coverage yet
  (`metadata-completeness` og:image, `agent-instruction` llms.txt
  guidance, homepage Organization `json-ld`) — hand-patched in the target
  repo this session, queued as real fixer work (see HANDOFF.md Next
  Actions #1).
- Identified an `is-agentic`-specific caching gotcha: `rescan` returned an
  identical cached result twice across a real production deploy; the score
  only moved (68 → 72, D → C) after a manual rescan trigger on
  is-agentic.com itself. `afdocs` re-crawls live on every `rescan` call, so
  this is isolated to the `is-agentic` scanner adapter.

### Status

First external validation that the scan/enhance/rescan loop holds up
against a real, previously-hand-built site rather than a fixture built to
exercise the fixer. Confirmed the fixer's "skip what's already there, never
overwrite" behavior works correctly against a site with prior organic
history. Fixer capability gaps and the is-agentic caching behavior are now
tracked in HANDOFF.md rather than being one-off manual patches next time.

---

## v0.4.0 — Fixer Coverage: og:image, Organization JSON-LD, agent-friendly 404

**Date:** 2026-09-08

### Changes

Closed the three fixer gaps identified in v0.3.0 (HANDOFF.md Next Actions
#1-2), all in `src/fixers/astro-starlight.js`:

- Added a `Head.astro` override template (site-wide `og:image` meta tag,
  homepage-only Organization JSON-LD) — `writeIfAbsent`'d, same as the
  existing Banner override.
- Added an `extractOrgInfo(source)` helper: regex-extracts `title`/`site`/
  `social[].href` out of the target's own `starlight({...})` config and
  bakes them into the written Head.astro as literals (name/url/sameAs).
  `description` is read live at request time via `getEntry('docs', 'index')`
  instead of extracted, since the homepage's own frontmatter description is
  already reliably present and stays in sync automatically. If `title`/
  `site` can't be found, the fixer still writes the og:image tag but skips
  the JSON-LD block and returns a warning — never invents org data.
- Added a `NOT_FOUND_PAGE` template written to `src/content/docs/404.md`
  (Starlight's own 404-page convention) — a short, deliberately generic
  recovery body (homepage link + `/llms.txt` pointer only, no product-specific
  section links a fixer can't know about).
- Generalized `patchAstroConfig` from Banner-only to a list of component
  overrides (`Banner`, `Head`), each independently skip-if-already-registered,
  sharing one `components: {}` block insert/creation path.
- Updated `scripts/verify-loop.js`'s `stripFixerOutput` to also strip
  `Head.astro`, `404.md`, and the `Head:` config line so the CI loop test
  still exercises a genuine before/after across all seven fixer outputs.
- Applied the new fixer to `examples/astro-starlight-cf-pages` (the
  checked-in reference fixture) so it stays a complete "fully enhanced"
  target, consistent with the four pre-existing fixer outputs already
  committed there.

### Verification

- `Astro.props.id` does **not** carry the homepage slug on current Starlight
  (0.42) — it's `Astro.locals.starlightRoute?.id === ''`; caught this only by
  actually building the fixture and grepping the output HTML for the JSON-LD
  script tag (it was silently absent on the first pass). `Astro.props` route
  data access is deprecated in favor of `Astro.locals.starlightRoute` per
  `@astrojs/starlight/props.ts`'s own deprecation note — worth remembering
  for any future Head/Banner-style override work.
- Ran a full `enhance` → `npm install` → `astro build` on both a scratch copy
  of the fixture and the checked-in fixture itself; confirmed in the built
  HTML: `og:image` present on every page, Organization JSON-LD present only
  on `/index.html` with `name`/`url`/`logo`/`sameAs`/`description` all
  populated from the fixture's own config + frontmatter, and `/404.html`
  carrying the recovery body.
- `node scripts/check-syntax.js` and `node scripts/verify-loop.js` both pass
  (afdocs score 0 → 96 on the stripped-and-rebuilt fixture).
- Not re-verified against `is-agentic` (the scanner these three fixes
  actually target) — that scanner is a live, third-party, non-deterministic
  service (see v0.3.0's caching note); `verify-loop.js` only asserts against
  `afdocs`, which doesn't score these checks.

### Status

All three fixer gaps from the docs.doverunner.com dogfood are now real,
tested fixer capabilities rather than one-off hand patches. Next real-world
validation is re-running `enhance` against a *fresh* (never hand-patched)
Astro+Starlight+Cloudflare-Pages site and confirming the `is-agentic`
`metadata-completeness`/`json-ld`/`agent-friendly-404` checks move as
expected — see HANDOFF.md Next Actions.

---

## v0.5.0 — Plain-Astro Fixer + Documented is-agentic Caching / smartypants Parity Gotchas

**Date:** 2026-09-08

### Changes

Dogfooded siteready against a real production Astro (no Starlight) +
Cloudflare Pages personal site during an unrelated agent-readiness fix
session there, then generalized what was learned back into siteready itself:

- Added `src/fixers/astro.js`, `applyAstroFixes(repoPath)` — the framework
  fixer for plain Astro sites with no `@astrojs/starlight` dependency:
  - `src/pages/404.astro` — real not-found page (Astro's own convention),
    written only if absent.
  - `public/robots.txt` — `Allow: /` for all agents, plus a `Sitemap:` line
    only when both a `site` value and `@astrojs/sitemap` are found in
    `astro.config.*` (never invents a sitemap URL that doesn't exist).
  - `src/utils/smartquotes.ts` + targeted warnings — written only if the
    repo has at least one `*.md.ts` route under `src/pages` that echoes a
    collection entry's raw `.body`/`entry.body` back verbatim and doesn't
    already reference "smart quotes"; each such route gets a named warning
    to wrap its served body in `smartQuotes()`. Deliberately does not edit
    the route itself — fixers only ever add new files, per CONTRIBUTING.md.
- `src/detect-stack.js`: `framework` is now `"astro-starlight"` (has
  `@astrojs/starlight`), `"astro"` (has `astro`, no Starlight), or `null`.
  `supported` now covers both, still gated on `platform === "cloudflare-pages"`.
- `src/enhance.js`: dispatches to the matching framework fixer via a
  `FRAMEWORK_FIXERS` lookup instead of hardcoding
  `applyAstroStarlightFixes` — the platform fixer call is unchanged and
  already framework-agnostic.
- Documented two real scanner/gotcha findings from the dogfood session in
  README.md ("Design notes") and SKILL.md:
  - **`is-agentic` caching**: rescanning right after a confirmed-live deploy
    returned the *identical* cached result (same `scanned_at`) as the scan
    taken before the deploy — closes the v0.4.0 Next Actions #3 item that had
    been open since the first time this was observed against
    `docs.doverunner.com`. `afdocs` re-crawls live every time and doesn't
    have this problem.
  - **markdown-content-parity vs. Astro's default smartypants**: a `.md.ts`
    route serving a collection entry's raw body will fail afdocs'
    `markdown-content-parity` check on quote-heavy content even when the
    served markdown is byte-for-byte correct, because Astro's default
    `remark-smartypants` curls quotes/apostrophes on rendered HTML only, not
    on the raw collection body. Root cause found by `curl`-diffing the live
    `.md` route against the live rendered page; this is what `smartQuotes()`
    exists to close. A smaller residual gap on Markdown-footnote-heavy posts
    (`[^1]` source vs. a bare rendered number) looks like a structural limit
    of that specific check rather than something fixable.

### Verification

- `node scripts/check-syntax.js` passes.
- Manually verified (not yet a `scripts/verify-loop.js`-covered fixture — see
  Next Actions): `rsync`'d a real production Astro+Cloudflare-Pages site into
  a scratch directory and ran `enhance` against the copy twice.
  - First run: correctly detected `astro + cloudflare-pages`; wrote
    `public/robots.txt` (with the correct `Sitemap:` URL, extracted from the
    site's own `astro.config.mjs`) and `functions/_middleware.js`; correctly
    skipped `src/pages/404.astro` (already present in the target) and did
    **not** write `smartquotes.ts` or warn about anything, because the
    target's two real markdown-mirror routes already referenced
    `smartQuotes()` by hand and its index/listing/about routes correctly
    don't match the `.body`-echoing heuristic.
  - Caught and fixed one false-positive round before that: an earlier
    version of the heuristic flagged *any* `*.md.ts` file, which incorrectly
    warned about listing routes and a data-driven `about.md.ts` with no raw
    body content at all. Requiring a `.body`/`entry.body` reference in the
    file before warning fixed it — confirmed zero warnings against the
    (already-fixed) real target and correct exclusion of its listing routes.
  - Second run: clean no-op — everything skipped, nothing rewritten.

### Status

siteready now has two Astro fixers (Starlight and plain) sharing one
Cloudflare Pages platform fixer, `package.json` at `1.1.0`. Not yet backed by
an automated fixture/CI test the way the Starlight fixer is (see HANDOFF.md
Next Actions #1) — verification so far is a real site's scratch copy, not a
`scripts/verify-loop.js`-covered synthetic project, and not yet re-verified
against a live scanner's before/after score delta on a site missing all
three fixes from scratch.

---

## v0.5.1 — Plain-Astro Fixer: CI Fixture Coverage

**Date:** 2026-09-08

### Changes

- Added `examples/astro-cf-pages/` — a from-scratch, minimal plain-Astro
  (no Starlight) reference fixture: home + about + a 3-entry `posts`
  collection with hand-rolled `.md.ts` mirror routes (including a root
  `index.md.ts`, needed so afdocs' single-page crawl — it only discovers
  more pages via `llms.txt`, which this fixer never writes — has a markdown
  mirror to test against). Checked in with `src/fixers/astro.js`'s output
  already applied, matching the Starlight fixture's "checked in after"
  convention.
- Rewrote `scripts/verify-loop.js` to loop over both reference fixtures
  (Starlight + plain) instead of hardcoding the Starlight one, each with its
  own strip/verify functions.
- Finding: afdocs' `overall` score is gated on `llms-txt-exists` — every
  other `categoryScores` entry comes back `null` whenever that check fails.
  Since `astro.js` deliberately never writes `llms.txt` (no content
  collection convention to build one from without guessing the site's
  routing), `overall` reads `0` before and after this fixer runs regardless
  of its actual fixes. Confirmed by hand-diffing the full check list: the
  fixer's real targets (`http-status-codes` via `404.astro`,
  `content-negotiation` via the Cloudflare Pages middleware) do flip from
  `fail` to `pass`. `verify-loop.js`'s `astro-cf-pages` fixture asserts on
  those individual checks instead of the gated `overall` score; documented
  in `examples/astro-cf-pages/README.md`.
- `package.json` bumped to `1.1.1` (patch — CI coverage for an already-
  shipped fixer, not a new subsystem).

### Status

Both Astro fixers now have automated, CI-covered reference fixtures via
`npm run verify-loop`. HANDOFF.md Next Actions #1 closed. Next Actions #2
(fresh real-site verification) still open, now with the added note that its
score check should target individual afdocs checks, not `overall`.

---

## v0.6.0 — Third Scanner: Ora (Full Ranker Behind Vercel's Is Agentic)

**Date:** 2026-09-08

### Changes

- Added `src/scanners/ora.js`. User found
  https://ora.ai/blog/is-agentic-with-vercel: is-agentic.com is a Vercel
  front end over Ora's public API (`POST /api/scan?include=essentials`,
  80/20/5-point simplified scoring). This adapter calls the full ranker
  instead — 127 checks across four layers (discovery, accessibility,
  usability, payments) — via the same endpoint without the `include` filter,
  using `format=audit` for the documented/versioned response shape. No CLI
  exists for Ora, so this is the first scanner adapter to call `fetch()`
  directly rather than going through `npx-runner.js`; the API is public and
  keyless for reads.
- Registered in `SUPPORTED_SCANNERS` (`src/scan.js`); added to `loop.js`'s
  hosted-scanner guard (generalized from a single `is-agentic` check to a
  list, since a second hosted-only scanner needed the same treatment).
- Caught and fixed one bug via a real scan (`vercel.com`, both raw adapter
  and full `node src/cli.js <url> --scanners ora` CLI path): Ora's `url`
  response field is its own report-page URL, not the scanned site —
  `finalUrl` is. `normalized.target` now reads `finalUrl`; added a
  `reportUrl` field (matches `is-agentic.js`'s existing convention) carrying
  the report-page URL separately.
- README.md: scanner table, `raw/` output list, adapter-contract section
  (documents the npx-runner exception for `ora.js` and why), and the
  existing is-agentic caching caveat now notes Ora's API exposes a real
  `force` param the adapter deliberately doesn't default to (rate-limited to
  6 forced scans/day).
- `package.json` bumped to `1.2.0` (minor — new scanner subsystem).

### Status

Three scanners now run side by side under one normalized report shape with
zero changes to `report.js`/`diff-report.js`. `ora.js` verified against a
real live site end-to-end (adapter + CLI + report rendering) but has no
fixture/CI coverage yet — `loop`/`verify-loop.js` can't reach hosted
scanners at all, so this needs the same real-deploy step as HANDOFF.md's
open Next Actions #2.

---

## v0.6.1 — ora Made Opt-In (Not a Default Scanner)

**Date:** 2026-09-09

### Changes

- Added `DEFAULT_SCANNERS` (`is-agentic`, `afdocs`) to `src/scan.js`, distinct
  from `SUPPORTED_SCANNERS` (all three). `ora` is now opt-in via
  `--scanners ora` instead of running by default on every `scan`/`rescan`.
- Reasoning (from user discussion): `is-agentic`'s score is computed from the
  same Ora API with `include=essentials` — a strict subset of `ora`'s full
  ranker, not independent data. With no fixer yet acting on `ora`'s extra
  checks, running both by default just doubled hosted-API cost for
  overlapping score data on every scan.
- Updated `src/cli.js` help text and README.md (scanner table + a new Design
  notes bullet) to document the opt-in status and the future consolidation
  path: if an `ora`-specific fixer ever ships, retire `is-agentic.js` in
  favor of `ora.js` requesting `include=essentials` in the same API call.
- `package.json` bumped to `1.2.1` (patch — default-set behavior fix, no new
  subsystem).

### Status

`scan`/`rescan` default to `is-agentic` + `afdocs`; `ora` available on
request. No code changes to `ora.js` itself — this only changed which
scanners run without `--scanners` specified.

---

## v0.7.0 — Scanner-Version Freshness (Override + Drift Check)

**Date:** 2026-09-09

### Changes

- `scanners/afdocs.js` and `scanners/is-agentic.js` now export
  `PACKAGE_NAME`/`PINNED_VERSION`; `PACKAGE_SPEC` resolves from an
  `AFDOCS_VERSION`/`IS_AGENTIC_VERSION` env var when set, falling back to
  the pinned constant otherwise. Lets a single run try a newer CLI release
  with no source edit, without changing the safe pinned default.
- Added `scripts/check-scanner-versions.js` (`npm run
  check-scanner-versions`): compares each pinned version against npm's
  latest published release (`registry.npmjs.org/<pkg>/latest`) and reports
  drift. Read-only — never touches the pin; a bump still needs
  `normalize()` re-verified against the new output first, per the existing
  pinned-CLI-versions rule.
- Motivation: user asked how to stay on the latest scanner engines without
  updating siteready itself, given agent-readiness scanning is a young,
  fast-moving category. `ora.js` already had no version to pin (direct API
  call); this closes the same gap for the two CLI-based scanners without
  reopening the silent-schema-break risk the pin exists to prevent.
- Documented in AGENTS.md (Standing Development Rules), README.md (new
  Design notes bullet), and `cli.js --help`.
- `package.json` bumped to `1.3.0` (minor — new tooling/mechanism).

### Status

Three scanners, two of them CLI-pinned with an escape hatch + drift
visibility, one (`ora`) always current by construction. No scanner pins
were actually behind at the time of this change (`check-scanner-versions`
reported both up to date).

---

## v0.7.1 — Weekly CI Wiring for check-scanner-versions.js

**Date:** 2026-09-09

### Changes

- Added `.github/workflows/scanner-version-check.yml`: runs
  `check-scanner-versions.js` on a schedule (Monday 09:00 UTC) plus
  `workflow_dispatch`, and files or updates a single
  `scanner-version-drift`-labeled GitHub issue when a pin is behind
  (`actions/github-script`, searches for an existing open issue with that
  label before creating a new one — no duplicate weekly issues). Never
  bumps the pin itself.
- `scripts/check-scanner-versions.js` now writes `behind=<bool>` to
  `$GITHUB_OUTPUT` when that env var is set, so the workflow step can
  branch on `steps.check.outputs.behind` instead of re-parsing stdout.
  Local `npm run check-scanner-versions` is unaffected (no `GITHUB_OUTPUT`
  outside Actions).
- Validated the workflow YAML with `npx js-yaml` and the `GITHUB_OUTPUT`
  write with a manual env-var simulation — no local GitHub Actions runner
  available to dry-run the scheduled trigger itself; flagged in HANDOFF.md
  Next Actions #9 to confirm via a manual `workflow_dispatch` after merge.
- `package.json` bumped to `1.3.1` (patch — wiring already-shipped tooling
  into CI, not new functionality).

### Status

`check-scanner-versions.js` (v0.7.0) now runs unattended weekly instead of
only on manual invocation. Not yet confirmed against a real Actions run.

---

## 2026-09-09 — Value-Proposition Doc (no version bump)

**Date:** 2026-09-09

### Changes

User asked a sharp question: since every scanner already returns a
`fix`/`recommendation` string per failing check, does siteready still add
anything over an agent with repo access just calling the scanners directly
and acting on that text? Talked it through, then wrote the conclusion into
README.md as a new "Why use this, instead of pointing an agent at the
scanners directly?" section (right after Status, before Usage). Docs-only
change — nothing about the running tool changed, so no version bump.

The honest conclusion, now in the README: the scan/report/normalization
layer is genuinely weaker as a pitch in an agent-native world (an agent
doesn't need one unified JSON schema across three scanners — it can read
each one's own `fix` field directly). The real, defensible value is the
**fixers** — turning a one-line scanner suggestion into idempotent,
cross-platform-verified code, backed by this project's own history of real
bugs an ad hoc fix would've hit (`smartQuotes()`'s smartypants-parity bug,
the false-positive `.md.ts` heuristic, the CRLF fixture-stripping bug,
`taskkill /t`, `is-agentic`'s caching trap, Ora's `url`-vs-`finalUrl` trap)
— plus the local **loop** proving a fix worked before anything ships. Also
wrote the honest limit: outside the Astro(+Starlight)+Cloudflare-Pages
combos a fixer covers, siteready is just a wrapper around scanner output
today.

### Status

Docs-only; `package.json` stays at `1.3.1`. Reframes the roadmap as
"fixer/platform coverage is the moat," not scanner count.

---

## 2026-09-09 — loop + Hosted Scanners via Tunnel (WIP, no version bump — decision pending)

**Date:** 2026-09-09

### Changes

User's framing: `loop`'s scan→enhance→rescan→diff-report only works for
afdocs (fetches the URL itself, `localhost` is fine); is-agentic/ora are
*hosted* — their crawler runs on Vercel's/Ora's own infrastructure and can
never reach `localhost` — so `loop` has hard-rejected them since v0.4,
forcing a real deployment to validate a fix with those two. Landed on
Cloudflare Quick Tunnels (`cloudflared tunnel --url`, no account/signup,
ephemeral `*.trycloudflare.com` URL) as the mechanism, chosen explicitly
over `localtunnel` and over "just document the limitation." Built:

- `src/lib/tunnel.js` (new): `startTunnel(localUrl)` spawns `cloudflared`
  via `spawnNpxCli`, parses the tunnel URL from its log output, self-checks
  reachability before returning, plus an 8s settle buffer
  (`PROPAGATION_BUFFER_MS`) added after Ora returned "Domain is not
  reachable" on a scan attempted before the route had propagated.
- `killProcessTree` extracted from `lib/local-server.js` into
  `lib/npx-runner.js` (shared Windows-`taskkill /t`-vs-POSIX-process-group
  teardown logic — pure move, no behavior change).
- `loop.js`: replaced the hard `throw` on `is-agentic`/`ora` with
  `startScanTarget()` — layers a tunnel on top of the local server when a
  hosted scanner is requested; falls back to the plain local server
  otherwise. Zero regression risk, confirmed via `npm run verify-loop`.
- `cli.js --help` updated to describe the tunnel behavior.

### Verification

Inconclusive, not a clean pass. First end-to-end test (`loop` against
`examples/astro-cf-pages --scanners ora`) failed with "Domain is not
reachable" — root-caused to a propagation race and fixed via the
reachability check + buffer above. Re-tested three more times (1 via `loop`,
2 via a standalone `startTunnel()` script) — all three hit a DNS resolution
failure (`ENOTFOUND`) for the `*.trycloudflare.com` hostname, reproduced
identically via `curl` and Node's `fetch`. Net: 1 success in 4 attempts.
cloudflared's own banner text: "these account-less Tunnels have no uptime
guarantee." Unclear how much is inherent to anonymous Quick Tunnels vs. this
sandbox's network path.

### Status

Committed as WIP — additive/opt-in, provably doesn't regress the default
path, but not verified reliable. Three options on the table, none
implemented: (1) retry with a fresh tunnel per attempt, (2) a named/
authenticated Cloudflare Tunnel (needs a CF account), (3) roll back to the
hard-reject. `package.json` stays at `1.3.1` until this is resolved — see
NEXT_ACTIONS.md #0. Do not describe "loop supports hosted scanners" as
shipped until re-verified.

---

## 2026-09-09 — Positioning, Tool Identity, and a Public-Repo Sanitization Miss (no version bump)

### Context

Docs-and-positioning session, no engine changes. Three threads, in order:
competitive differentiation against GEO skill packs; resolving whether this
project is a "skill" or a "tool"; and a review of the long-unmaintained
`siteready-plan.md`, which turned up a disclosure problem.

### Changes

**Positioning vs. GEO tooling.** Prompted by
`github.com/Cognitic-Labs/geoskills` — six prompt-only skills (`geo-audit`,
`geo-fix-*`, `geo-compare`, `geo-monitor`) that score a URL and emit
recommendations. Added a README section (`How this differs from GEO /
prompt-based audit skills`) naming it explicitly and arguing four axes:
third-party scanner scores vs. a model grading itself (reproducible and
citable vs. neither); fixes as debugged code vs. templates (the
`smartQuotes()`/`remark-smartypants` case is the standing proof); the loop as
a falsification step an advisory tool structurally can't add; and
agent *action* (negotiation, `.md` mirrors, Ora's payments/ARD/A2A layer) vs.
GEO's agent *citation*. Closes by conceding where a URL-only pack wins:
coverage outside the supported fixer stacks, plus compare/monitor features
siteready lacks. Also added a positioning paragraph to the intro.

**Tool-vs-skill identity resolved: it's a tool.** The code already agreed
(shebang, real `bin`, no library exports) — the ambiguity was packaging and
docs. `package.json`: dropped `private: true`, added
`repository`/`homepage`/`bugs`/`keywords` and a `files` whitelist (`npm pack
--dry-run`: 25 files, 42.5 kB, no `examples/`, `out/`, or internal docs).
README: new `What this is: a tool, not a skill` section framing two equal
front doors onto one engine (humans → the `siteready` binary, agents →
`SKILL.md`), an `Install` section, and every usage example rewritten to
`siteready <command>` with `node src/cli.js` noted as the from-source form.
`SKILL.md`: opening reframed as a thin adapter with no logic of its own, and
it now prefers a PATH `siteready` binary over the `node <skill-dir>/src/cli.js`
form. `AGENTS.md`: added as standing rule #1, including the invariant that
keeps it honest — **`SKILL.md` never implements behavior; new capability lands
in `src/` so both front doors get it in the same commit.**

**`siteready-plan.md` frozen, and sanitized.** The plan hadn't been updated
since the v1.0 cut and had drifted into contradicting the codebase (it called
the project "a Claude Code **skill**" in §1/§4, and described a TypeScript
`scripts/`-based architecture that was never built). Rather than revive it as
a live doc — `HANDOFF`/`NEXT_ACTIONS`/`ISSUES`/`WORKLOG` already own that
role, and a second live plan just re-creates the drift — it was frozen: a
header routing readers to the live docs, the design rationale that exists
nowhere else preserved (CLI-first over UI scraping, the framework/platform
axis split, `enhance` never commits, the npx-layout bug, CF Pages' inability
to branch on `Accept`), the ten dated update notes folded into the sections
they belonged to, the v1.0 scaffolding checklist finally checked off, and a
new §13 tabulating the nine places the plan is now known to be wrong.

### The disclosure finding

Reviewing that file surfaced the real issue: **it was sitting at the root of
the public `dkdev24/siteready` repo still carrying the origin project's
identity** — the internal docs hostname, internal planning/report document
filenames, objective/KPI references, internal wiki mentions, and relative
links into the private source repo's `references/` tree. §3 of that very file
is the sanitization boundary it violated. Root cause: the v1.0 sanitization
pass (v1.0 entry, "update 7") deliberately covered the README, the example
fixture, and code comments — but not the plan, because at that point the plan
still lived in the private repo and only moved across later, after the
boundary had been declared satisfied. Two smaller leaks of the same hostname
were found and fixed in `ISSUES.md` and `NEXT_ACTIONS.md`.

All sanitized in the working tree. **Not resolved:** `git log -S` confirms the
strings remain in already-pushed public commits, so history and forks still
expose them — logged as NEXT_ACTIONS.md #11 (DECISION NEEDED) with the two
options (accept, or `git filter-repo` + force-push). History was deliberately
left untouched: destructive, irreversible, and needs an explicit go-ahead.
`WORKLOG.md`'s own four mentions were also left in place on purpose — past
entries are append-only per AGENTS.md, and unlike the plan they're honest
historical record rather than a design doc presented as current state.

### Verification

`npm run lint` clean (17 files). `npm pack --dry-run` clean. Repo visibility
confirmed PUBLIC via `gh repo view`. `npm` names `siteready` and `site-ready`
both confirmed unclaimed. No `src/` changes, so `verify-loop` was not re-run.

### Status

Docs only; `package.json` stays at `1.3.1`. NEXT_ACTIONS gained four items:
#11 (git-history sanitization decision), #12 (npm publish decision — the
package is publishable but unpublished, so the README's `npm install -g`
instructions are a promise not yet kept), #13 (fixer coverage as the real
competitive gap, Next.js + Vercel highest-leverage), #14 (compare + monitor
parity). NEXT_ACTIONS #0 (the tunnel decision) is untouched and still the top
blocker.

---

## 2026-09-09 — Git-History Sanitization Decision: Accepted As-Is (no version bump)

Follow-up to the entry above. NEXT_ACTIONS.md #11 is resolved: Daniel accepted
option (a) — the internal references remaining in the **public** repo's pushed
git history stay, no `filter-repo`, no force-push. Reasoning on record: the
material is mildly-sensitive employer context rather than credentials, the
hostname belongs to a publicly-reachable site anyway, and a rewrite wouldn't
reach existing forks, clones, or caches regardless. The prior session's docs
commit was merged to `main` and pushed (`552ee88`).

Documented so it isn't re-litigated: #11 is struck through but kept as the
standing record of what's in history and why it's fine; HANDOFF.md's "Right
Now" moves it to a "settled, don't reopen" line and returns #0 (the tunnel
decision) to sole top-blocker status; and AGENTS.md gains a standing rule
stating the boundary **for new writing only** — no internal hostnames,
document/wiki names, objective/KPI references, or private-repo links; describe
dogfooded sites generically, since the technical finding is the point and the
identity never is. The rule explicitly tells future sessions not to re-open the
accepted history or try to purge past `WORKLOG.md` entries, which are
append-only in any case.

---

## v1.4.0 — Tunnel Retry (Hosted Scanners in `loop`) + Ora Rate-Limit Disclosure

**Date:** 2026-09-09

### Context

Resolves NEXT_ACTIONS.md #0, the standing top blocker. The previous session
built Cloudflare Quick Tunnel support so `loop` could exercise the *hosted*
scanners (is-agentic, ora) against a local preview server, but shipped it as
WIP: 1 success in 4 attempts, with `ENOTFOUND` DNS failures on the
`*.trycloudflare.com` hostname. Three options were on the table; Daniel chose
option (1), retry with a fresh tunnel per attempt.

### Changes

- `src/lib/tunnel.js`: `startTunnel()` now loops over up to 3 attempts
  (`DEFAULT_ATTEMPTS`, overridable per-run via the `SITEREADY_TUNNEL_ATTEMPTS`
  env var, same pattern as `AFDOCS_VERSION`/`IS_AGENTIC_VERSION`). The old
  single-shot body moved verbatim into `startTunnelOnce()`; the retry unit is
  deliberately a **whole tunnel** — kill the connector, spawn a new one — not
  a re-probe of the same URL, because the observed failure is that the
  hostname cloudflared hands out never resolves at all. Re-probing that URL
  can never recover; a fresh tunnel gets a fresh random hostname, which does.
  On exhaustion it throws one aggregated error listing every attempt's failure
  and naming the env var and the "scan a deployed URL instead" way out.
- Two robustness fixes found while wiring the retry, both of which previously
  cost a full 30s timeout or worse:
  - a `child.on("error")` handler — without a listener a spawn failure was an
    unhandled `'error'` event that would take the whole process down instead
    of failing just that attempt;
  - `waitForReachable()` now takes `getExitError` and bails the moment the
    connector dies mid-probe, so a dead tunnel spends its remaining budget on
    the next attempt rather than polling a corpse.
- `cli.js --help`: documents the retry and the env var.

### Verification

Three passes, all clean:

1. **Retry/failure path**, forced: tunnelled to a port with no listener
   (`SITEREADY_TUNNEL_ATTEMPTS=2`) so no attempt could ever become reachable.
   Both attempts ran, each got a *different* hostname (confirming a genuinely
   fresh tunnel, not a re-probe), and the aggregated error listed both.
2. **The real `loop` run** NEXT_ACTIONS.md #0 demanded:
   `node src/cli.js loop examples/astro-cf-pages --scanners ora` — exit 0, both
   the baseline and the post-enhance re-scan tunnels came up on attempt 1, Ora
   scored both (27/100 → 27/100; the fixture already has the fixes committed,
   so `enhance` correctly "wrote nothing (already applied)" — the flat delta is
   the fixture, not a tunnel or fixer problem, and is exactly the gap
   NEXT_ACTIONS.md #2 exists for).
3. **Reliability re-measurement**, since the whole blocker was a success rate:
   6 sequential single-attempt tunnels against a real local origin, each
   fetched end to end — 6/6, ~19–35s each. With the loop's 2, that's 8/8 today
   against last session's 1/4. The earlier failures therefore look transient/
   environmental rather than inherent to Quick Tunnels, and retry is headroom
   over a bad network day rather than a workaround for a permanent defect.

`npm run lint` and `npm run verify-loop` both pass (verify-loop still runs
afdocs only, deliberately — see NEXT_ACTIONS.md #7).

### Status

Shipped. `loop` supporting hosted scanners is now accurate to say out loud.
Residual risk is documented rather than solved: Quick Tunnels are anonymous
and best-effort by design, so a run can still exhaust all 3 attempts; if that
becomes routine rather than rare, the fallback remains a named/authenticated
Cloudflare Tunnel (option 2, needs a CF account).

### Follow-on: Ora rate limits made visible to users

Daniel's point: the Ora API's rate limits were real constraints that only
existed in a source comment and one line of README "Design notes" — a user
running `--scanners ora` had no way to know what they were spending. Verified
the numbers against Ora's own docs (https://ora.ai/docs, the reference link,
already cited in `ora.js`) rather than trusting the repo's copy: **10 scans/min
burst, 30 per rolling 24h, 6 of those force/cache-bypassing, all per IP; HTTP
429 with a `Retry-After` header; responses from the 6-hour freshness cache
never consume quota.** The repo's existing numbers were correct.

- `src/scanners/ora.js`: a 429 now gets its own error instead of the generic
  `${status} ${statusText}` dump — it names all three quotas, echoes Ora's
  `Retry-After` (with a sane fallback when the header is absent), explains that
  cache hits are free so it's *distinct* URLs that burn quota, and links the
  docs. Smoke-tested both branches with a stubbed `fetch`.
- `cli.js --help`, README "Design notes", and `SKILL.md` all state the limits
  and link `ora.ai/docs`.

Two things corrected mid-write rather than shipped wrong:

1. A draft of the 429 message told users to avoid `--force`. There is no such
   flag — `force` is an adapter-internal default of `false` and the CLI never
   exposes it, so the message would have sent people looking for a flag that
   doesn't exist. Now it says siteready never forces, so the force quota isn't
   what they hit.
2. A draft of the `SKILL.md` guidance told the agent to report the other
   scanners' results and note that Ora was rate-limited. **`scanTarget()` can't
   do that** — it awaits scanners in a bare loop and only calls `buildReport()`
   after all of them return, so any one failure discards the successful
   scanners and writes no report at all. Documented the real behavior instead
   of quietly rewriting the orchestrator, and filed the gap as NEXT_ACTIONS.md
   #15: worth fixing (a slow afdocs+is-agentic scan shouldn't be lost to a rate
   limit on an opt-in third scanner), but it changes the report contract —
   per-scanner error state, partial scoring, and `diff-report` refusing to
   compare a baseline against a re-scan missing a scanner — so it's a design
   decision, not a patch.

## 2026-09-09 — Real-deploy verification of `enhance` score delta (no version bump)

Ran NEXT_ACTIONS.md #2 end to end against `danielkimdev-astro` (public URL
`danielkimdev.com`, plain Astro + Cloudflare Pages, sibling repo in the same
parent folder as this one): baseline `scan` -> `enhance` (no `--pr`) ->
reviewed the diff -> committed + pushed directly to `main` (user chose this
over `--pr` since it's their own site) -> waited for the Cloudflare Pages
deploy -> `rescan --baseline` -> `diff-report`.

`enhance` wrote two new files (`public/robots.txt`, `functions/_middleware.js`
for content negotiation); `src/pages/404.astro` already existed and was
skipped. Both `is-agentic` (94/100) and `afdocs` (98/100) came back **bit-for-
bit identical** pre- and post-deploy, including the full backlog list. Checked
`http-status-codes` and `content-negotiation` directly in both report.jsons:
both were already `pass` at baseline, so the new files didn't move anything.

Conclusion: the scan -> enhance -> deploy -> rescan -> diff pipeline itself
works correctly (this is the first time it's been run against a real prod
deploy rather than a local `loop` fixture) — but this site was already too
close to fully-fixed to serve as the "does the score move" test case.
NEXT_ACTIONS.md #2 is closed; a follow-up (finding/building a genuinely
fixer-naive site) would be a new item if pursued.

## 2026-09-09 — Fix: `enhance` duplicated `_middleware.js` next to existing `_middleware.ts` (no version bump)

The real-deploy test above (previous entry) had a bug: `enhance` wrote
`functions/_middleware.js` on `danielkimdev-astro` even though the repo
already had a hand-written `functions/_middleware.ts` doing the same job
(content negotiation, with a more complete section-index fallback). Root
cause: `src/platforms/cloudflare-pages.js`'s pre-existing-middleware check
(`applyCloudflarePagesFixes`) only ever tested `existsSync` on the literal
`_middleware.js` path — it never accounted for `.ts`, which Cloudflare Pages
Functions support equally.

This dedup logic was previously verified (v0.3.0, `docs.doverunner.com`) but
only against a `.js`-vs-nothing case; neither `examples/astro-cf-pages` nor
`examples/astro-starlight-cf-pages` has ever had a `.ts` middleware fixture,
so `verify-loop` never exercised this branch.

Fix: the check now looks for `_middleware.js` OR `_middleware.ts` and skips
if either exists. Cleaned up the duplicate on `danielkimdev-astro` directly
(removed `_middleware.js`, kept the pre-existing `.ts`, pushed). Added
`scripts/check-middleware-dedup.js` (new, wired into `npm run lint`) — a
small `assert`-based check exercising `applyCloudflarePagesFixes` directly
against temp dirs for the three cases (no middleware / `.js` exists / `.ts`
exists) rather than extending `verify-loop`'s fixtures, since seeding a
working `.ts` middleware into a fixture would change that fixture's baseline
`content-negotiation` score and break its existing assertions.

## v1.5.0 — Next.js + Vercel fixer (NEXT_ACTIONS.md #13)

**Date:** 2026-09-10

### Changes

- New `src/fixers/nextjs.js` (framework) + `src/platforms/vercel.js` (platform), same additive
  contract and `{ written, skipped, warnings }` shape as the Astro fixers — no changes to any
  already-shipped fixer/platform file. `nextjs.js` deliberately stays as small as `astro.js`: no
  llms.txt or markdown-mirror generation (no content-collection convention to build one from), just
  a real `app/not-found.js` and a permissive `robots.txt` (with a `Sitemap:` line only if
  `next-sitemap.config.js` declares a `siteUrl`).
- `vercel.js` writes a root `proxy.js` for `Accept: text/markdown` negotiation, mirroring
  `cloudflare-pages.js`'s middleware. Caught two things before shipping, both from actually running
  `next build`/`next start` against the fixture rather than trusting the pattern by inspection:
  1. **File convention**: Next.js 16 deprecated `middleware.js` in favor of `proxy.js` (same
     default-export shape) — building the fixture with the old name printed the deprecation warning
     directly; switched to `proxy.js` before shipping. The dedup check still recognizes both names
     (and both `.js`/`.ts`, and both repo-root/`src/`) so it never re-duplicates an older project's
     `middleware.*` — directly applying the lesson from the `_middleware.js`/`.ts` duplication bug
     fixed earlier this session.
  2. **NextResponse.next() vs raw fetch(request)**: an early draft fell through to `fetch(request)`
     to continue normal routing — self-fetching the original request risks the proxy re-intercepting
     its own outbound request. Replaced with `NextResponse.next()`, the documented pattern. Even so,
     verified against a real `next start` server that the `Vary: Accept` header appended to that
     passthrough response does **not** survive onto statically-cached HTML responses (only the `.md`
     branch's response reliably carries it) — documented as a known gap in the file's own comment
     rather than silently shipped as fully working; the negotiation mechanism itself is unaffected.
- `detect-stack.js`: added `nextjs` framework detection (`next` in deps) and a Vercel-default
  platform fallback for a Next.js project with no platform config file (same reasoning as the
  existing Astro → Cloudflare-Pages default — Vercel is Next.js's own zero-config target).
- `enhance.js` had a latent gap: it hardcoded `applyCloudflarePagesFixes` regardless of
  `stack.platform`, so no second platform could ever have worked even with a fixer written for it.
  Generalized to a `PLATFORM_FIXERS` dispatch map alongside the existing `FRAMEWORK_FIXERS` one.
- `lib/local-server.js`'s `startLocalServer` only knew `wrangler pages dev` (Cloudflare Pages) —
  extended with a `next start` branch (spawns the project's own `npm run start`, not an npx-resolved
  package) so `loop`/`verify-loop.js` can serve a Vercel-platform fixture locally too. `next start`
  specifically, not a static export — Proxy/Middleware doesn't run under `output: 'export'`.
- New `examples/nextjs-vercel` fixture: minimal Next.js App Router site (home, about, two posts),
  `.md` siblings for every page living as ordinary static files under `public/` (no markdown-mirror
  *route* needed — Next.js has no `.md.ts`-style convention to hand-roll, and `vercel.js`'s proxy
  only needs a `.md` file to exist at `<path>.md`, not how it got there). Checked in with both
  fixers already applied; `scripts/verify-loop.js` strips `app/not-found.js`, `public/robots.txt`,
  `proxy.js` back out to test the "before" state, same pattern as the Astro fixtures.
- `verify-loop.js`: added the `nextjs-vercel` fixture entry. Asserts `content-negotiation` flips
  fail → pass (confirmed: **fail → pass**, a real, verified delta — unlike the `danielkimdev.com`
  real-deploy test in NEXT_ACTIONS.md #2, this one actually moves). Doesn't assert
  `http-status-codes` — Next.js's own built-in 404 fallback already returns a real 404 with no
  fixer involved, so that check passes before and after on this fixture; only `content-negotiation`
  is the fixer's real contribution here. `overall` is gated at 0 by the missing `llms.txt`, same as
  both Astro fixtures — expected, not a bug (see `astro-cf-pages/README.md`).
- README/AGENTS.md: updated every "Astro (± Starlight) + Cloudflare Pages only" scope claim (status
  table, "Where this argument fully favors...", the GEO-comparison section, `lib/local-server.js`'s
  description, the architecture tree's `examples/` listing, the Node-version note) to include
  Next.js + Vercel and the new fixture. Two pre-existing gaps fixed in passing since the block was
  already being edited: the architecture tree was missing `astro-cf-pages` entirely, and the
  Node-version note didn't mention `next@16` needs Node ≥20.9 (CI's Node 22 already satisfies it).

### Verified

- `npm run lint` (syntax + the middleware-dedup regression check from the prior fix).
- `node src/cli.js enhance examples/nextjs-vercel` on the already-fixed fixture: all three files
  correctly skipped, confirming idempotency (the CONTRIBUTING.md testing requirement).
- `npm run verify-loop`: all three fixtures pass, including the new one —
  `afdocs check content-negotiation: fail -> pass` on a stripped `examples/nextjs-vercel` copy,
  served locally via the new `next start` support.
- One real debugging detour: a manually-installed `node_modules/` I'd left sitting in
  `examples/nextjs-vercel/` (from testing the fixture directly, outside `verify-loop.js`) got
  faithfully-but-corruptly copied by `fs.cp()` into each temp fixture copy — symlinked binaries
  like `node_modules/.bin/next` didn't survive the copy intact, producing two different confusing
  Next.js-internal errors (`Invariant: Expected workStore to be initialized`, then
  `Cannot find module '../server/require-hook'`) that had nothing to do with the fixer code. Root
  cause, not the errors' surface text: deleted the stray `node_modules`/`.next` so the fixture
  matches the other two (gitignored, installed fresh per temp copy by `ensureInstalled`) — resolved
  cleanly once isolated.

---

## v1.5.1 — Partial-Scan Resilience (NEXT_ACTIONS.md #15)

**Date:** 2026-09-10

### Changes

- `src/scan.js`'s `scanTarget()`: each scanner call now runs inside its own try/catch instead of
  one unguarded loop. A scanner that throws (Ora 429, a network blip) is pushed to an `errors` array
  instead of aborting the whole scan — the scanners that already succeeded still produce a report.
- `src/report.js`'s `buildReport()` takes that `errors` array as a third argument and records each
  failed scanner as `{ scanner, error }` under `report.scanners[name]`, plus a new top-level
  `report.partial: true` flag when any scanner failed. Nothing is silently dropped — `renderMarkdown()`
  prints a `**FAILED** — <message>` block for an errored scanner instead of assuming `.score`/`.checks`
  exist.
- `src/diff-report.js`'s `buildDiffReport()`: a scanner with `.error` set (in either the baseline or
  the re-scan) is now treated the same as an absent scanner — `comparable: false` with a reason
  naming which side failed and why, instead of crashing on a missing `.checks` array.
- `src/cli.js`: `scan` and `rescan` both print a warning line naming the failed scanner(s) when
  `report.partial` is true, via a new small `failedScannerNames()` helper.
- `SKILL.md` and `src/cli.js --help`: updated the Ora-429 guidance — it no longer says a rate limit
  "takes the whole scan down"; it now describes the partial report, `partial: true`, and the
  per-scanner `error` shape, and tells the agent to relay which scanner failed rather than treating
  the whole run as failed.

### Verified

- `npm run lint` (syntax check, 19 files).
- Inline smoke check (not committed as a test file — this repo has no test framework, only
  `scripts/verify-loop.js` and `scripts/check-syntax.js`): built a report with one healthy scanner
  and one `{ error }` scanner, asserted `report.partial`, the `FAILED` markdown block, and that
  `buildDiffReport()` marks the errored scanner `comparable: false` with a reason string naming the
  error while the healthy scanner still diffs normally.

---

## v1.6.0 — Multi-Site Compare + Score-Over-Time Monitor (NEXT_ACTIONS.md #14)

**Date:** 2026-09-10

### Changes

- New `src/compare.js`: `buildCompareReport(sites)` takes already-scanned `{ target, report }`
  pairs and renders an N-way per-scanner score/grade table (`renderCompareMarkdown`), written via
  `writeCompareReport()` as `compare-report.json`/`.md`. No new scanning logic — reuses each site's
  normalized report as-is, including the `{ error }` shape from v1.5.1's partial-scan handling
  (rendered as `FAILED: <message>` in a comparison cell instead of a blank).
- New `src/monitor.js`: `collectHistory(outRoot, target)` reads every `<outRoot>/*/report.json`
  (whatever `scan`/`rescan` already wrote), matches by the report's own `target` hostname (not by
  parsing directory-name conventions, which would break the moment a hostname itself contains a
  dash), and sorts oldest-first. `buildMonitorReport()` builds the score-over-time timeline and
  flags regressions between every consecutive pair of scans by reusing `buildDiffReport()`'s
  check-level fixed/regressed logic (not just an overall-score delta) — same approach
  `diff-report.js` already used, no new comparison logic invented.
- `src/cli.js`: two new commands.
  - `compare <url> <url> [<url> ...] [options]` — scans each target **one at a time**, not fanned
    out, because Ora's rate limit (10/min, 30/day) is per-IP and N concurrent distinct hosts would
    burn through it fast; writes each site's full report under `<out>/<hostname>/` plus the
    aggregate `compare-report.*` at the top of `<out>`.
  - `monitor <url> [--out-root <dir>] [--out <dir>]` — no new scanning; reads back what's already on
    disk. Defaults `--out-root` to `./out`.
  - New `--out-root` flag in `parseFlags`; factored the inline hostname-extraction IIFE in
    `outDirFor()` into a shared `hostnameFor()` used by both new commands too.
- `README.md`/`SKILL.md`: added both commands to the usage tables/examples and the output-files
  list; `--help` text extended with a `compare`/`monitor` paragraph each.

### Verified

- `npm run lint` (syntax check, 21 files).
- Inline smoke check per module (no test framework in this repo, same as v1.5.1): `compare.js`
  against two synthetic reports with different scores — asserted the per-target score fields and
  the rendered markdown table row. `monitor.js` against two synthetic `report.json` files written
  to a temp `out/` (same hostname, second one regressed a check from pass to fail) — asserted
  `collectHistory()` found both in order and `buildMonitorReport()` flagged exactly one regression,
  surfaced in the rendered markdown's "Regressions (1)" section.
- `node src/cli.js --help` manually reviewed for the new usage lines and option paragraphs.

---

## v1.7.0 — Site-Type Filtering (NEXT_ACTIONS.md #10)

**Date:** 2026-09-10

### Changes

- New `src/site-types.js`: `isApplicable(checkId, siteType)` and `applySiteTypeFilter(normalized,
  siteType)`. Ground-truthed against Ora's live check catalog (`GET https://ora.ai/api/checks`,
  fetched today — **184 checks** across discovery/access/usability/payments, not the "127" ora.js's
  own top-of-file comment claims; logged as a data point on NEXT_ACTIONS.md #8, not fixed there,
  since re-verifying `normalize()` itself is out of this item's scope). The exclusion set
  (`NOT_APPLICABLE_TO_CONTENT`) is deliberately a conservative subset, not all 184 checks classified:
  the entire Payments layer (9 checks, unambiguously commerce/API-specific) plus the API-transport
  checks named in NEXT_ACTIONS.md #10 and ISSUES.md's volatility entry as the motivating example
  (`openapi-spec`, `oauth-support`, `rate-limit-headers`, `api-versioning-policy`,
  `scoped-permissions`, `json-error-responses`, their close siblings, and the `public-api` check they
  all depend on). The other ~150 checks (MCP, GraphQL, accessibility, discovery-layer) were left
  alone — either broadly applicable regardless of site type or needing product judgment this tool
  has no authority to guess safely. is-agentic and Ora share this one map (`is-agentic` calls Ora's
  API with `include=essentials` — same check ids). afdocs' own checks are all inherently
  content/doc-site checks, so nothing needed excluding there.
- `applySiteTypeFilter()` marks each check `applicable: true|false` and — only for scanners that
  report per-check `earnedScore`/`maxScore` (afdocs, Ora; `is-agentic`'s `checks[]` only lists
  non-passing issues and never exposes per-check weights) — recomputes `score.overall` net of the
  excluded checks, flagged via `scoreAdjustedForSiteType`. `summary` is left as the scanner reported
  it; the excluded checks are always listed under `notApplicable` so nothing is silently hidden, even
  for `is-agentic` where the score itself can't be adjusted.
- `src/report.js`'s `buildReport()` takes a `{ siteType }` option, applies the filter per scanner,
  and records `report.siteType` (`"auto"` when omitted) at the top level. `renderMarkdown()` gained a
  "Not applicable for this site type" section per scanner, with a note on whether the score above was
  actually adjusted.
- `src/diff-report.js`'s `buildDiffReport()` compares `baseline.siteType` vs `rescan.siteType` and
  sets `siteTypeMismatch` when they differ; `renderDiffMarkdown()` prints a warning so a score delta
  isn't misread as a real fix/regression when it's actually a site-type change.
- `src/scan.js`'s `scanTarget()` validates `siteType` up front (before running any scanner — a typo'd
  value shouldn't burn Ora's rate limit before failing) and threads it into `buildReport()`.
  `src/loop.js`'s `runLoop()` threads it through too, for CLI/human parity.
- `src/cli.js`: new `--site-type <content|api|application|auto>` flag on `scan`/`rescan`/`compare`/
  `loop`. `rescan` defaults to the baseline report's own `siteType` when not overridden (so a plain
  re-run can't silently drift into a mismatch) and prints a warning if `diff.siteTypeMismatch` fires
  anyway. `--help` documents the flag.
- `README.md` (new Design notes entry, usage example), `SKILL.md` (usage example + guidance telling
  the agent to ask before applying it, since it changes the score's meaning), `ISSUES.md` (updated
  the `is-agentic` volatility entry: mitigated for `ora` directly, NOT resolved for `is-agentic`
  itself since its score can't be adjusted — entry stays open, not removed, per AGENTS.md's ISSUES.md
  rule).

### Verified

- `npm run lint` (syntax check, 22 files).
- Inline smoke check (no test framework in this repo, same pattern as v1.5.1/v1.6.0):
  `isApplicable()` against real check ids (`openapi-spec` excluded for `content`, included for `api`;
  a content-discoverability id always applicable; unfiltered when `siteType` is omitted).
  `applySiteTypeFilter()` against three synthetic scanner shapes — Ora-shaped (per-check weights
  present): score recomputed correctly excluding two API/payments checks, `scoreAdjustedForSiteType:
  true`. is-agentic-shaped (weights always null): score left unchanged, `scoreAdjustedForSiteType:
  false`, excluded check still listed in `notApplicable`. afdocs-shaped (no exclusions apply): pure
  pass-through, score unchanged. `buildReport()` with/without `siteType` (recorded field, filter
  applied only when opted in — confirms the "default stays unfiltered, additive only" requirement).
  `buildDiffReport()` between an `auto` baseline and a `content` re-scan: `siteTypeMismatch` correctly
  populated.
- `node src/cli.js --help` and a direct `scanTarget()` call with an invalid `--site-type` value
  (confirmed it throws before any scanner runs, not after).

## v1.7.0 — First npm Publish (NEXT_ACTIONS.md #12)

**Date:** 2026-09-10

### Changes

- No code changes. Published the existing `1.7.0` to the public npm registry: `npm publish` under
  the `danielkimdev` npm account, default access, tag `latest`. Package name `siteready` was
  unclaimed. 31 files, 56.2 kB tarball, matches the `files` field
  (`src/`, `scripts/`, `SKILL.md`, `README.md`, `CONTRIBUTING.md`, `LICENSE`) — no `examples/`,
  `out/`, or internal docs in the published tarball.
- npm printed a cosmetic auto-correct warning (`"bin[siteready]" script name was cleaned`) and
  rewrote `bin.siteready` in the repo's own `package.json` from `"./src/cli.js"` to `"src/cli.js"`
  (npm normalizes bin paths on publish, in place, not just in the published manifest). Committed
  as-is — functionally identical, `npm view siteready bin` confirms the registry copy resolves
  correctly. No action needed.

### Verification

- `npm whoami` confirmed the logged-in account before publishing.
- `npm view siteready version` returned 404 pre-publish (name free), then `1.7.0` post-publish.
- `npx --yes siteready@1.7.0 --help` from outside the repo (`/tmp`) printed the real CLI help,
  confirming the published package is installable and its bin entry resolves.
- README's `npm install -g siteready` / `npx siteready` quickstart (previously aspirational, per
  NEXT_ACTIONS.md #12) is now accurate — no README edit needed, it already documented both the
  published-package and source-checkout (`git clone` + `npm link`) paths correctly.

### Follow-up

- NEXT_ACTIONS.md #12 closed. Unblocks #16 (docs site + GitHub Pages), which can now show a real
  `npx siteready` quickstart.

## v1.7.0 — Docs Site via GitHub Pages (NEXT_ACTIONS.md #16)

**Date:** 2026-09-10

### Changes

- New `docs/`: `index.md` (landing pitch + quickstart), `install.md`, `cli-reference.md`,
  `contributing.md` (thin pointer to `CONTRIBUTING.md` at the repo root — not duplicated).
  Content adapted from README.md's existing Install/Usage/enhance sections; architecture and
  design-rationale detail stays README-only (linked, not copied) to avoid two sources of truth.
- `docs/_config.yml`: `theme: jekyll-theme-minimal`. Plain Markdown, GitHub Pages' built-in Jekyll
  build — no docs-generator dependency (ruled out Starlight: would've added a build step and a
  dependency with no home in `src/`, against AGENTS.md's tool-not-skill philosophy).
- Enabled GitHub Pages via `gh api -X POST repos/dkdev24/siteready/pages` with
  `source[branch]=main`, `source[path]=/docs` — no separate `gh-pages` branch, no Actions workflow;
  GitHub's own legacy Jekyll build handles it on every push to `main` that touches `docs/`.
- Live at https://dkdev24.github.io/siteready/.

### Verification

- `gh api repos/dkdev24/siteready/pages` before enabling returned 404 (Pages not yet configured);
  after the POST, returned `{"source":{"branch":"main","path":"/docs"},"html_url":"https://dkdev24.github.io/siteready/", ...}`.
- Manually re-read every new page for accuracy against the CLI's actual current behavior (commands,
  flags, output files) rather than re-deriving from memory, and for AGENTS.md's public-repo
  sanitization rule (no internal identifiers) — all content traces back to already-sanitized
  README.md prose.

### Follow-up

- NEXT_ACTIONS.md #16 closed.

## 2026-09-10 — README Trimmed to Docs Site (no version bump)

**Date:** 2026-09-10

### Changes

- README.md cut 421 → ~145 lines. Moved detailed/contributor-facing content out to the `docs/`
  site published in the entry above, replacing it in README with a short teaser + link:
  - "Why use this" + GEO-comparison essay (~82 lines) → new `docs/why.md`, full text preserved.
  - Architecture tree + Design notes + Cross-platform notes (~175 lines) → new `docs/architecture.md`,
    full text preserved.
  - Usage command list + output-file table + "How enhance works" → already covered by
    `docs/cli-reference.md` (written in the prior session); README now just has a 5-line teaser.
  - Fixer-by-fixer rationale (plain-Astro/Next.js scope limits) → appended to `docs/install.md`'s
    Status section.
  - Also corrected a stale claim carried over into `docs/why.md`: the GEO-comparison's "siteready
    doesn't have compare/monitor yet" line was already false as of v1.6.0 — fixed while moving it.
- Updated live cross-references that pointed at the now-moved README sections: `SKILL.md` (two
  spots), `AGENTS.md` (one spot), `CONTRIBUTING.md` (one spot) now point at `docs/architecture.md`
  / `docs/cli-reference.md` instead of "README.md Design notes" / "Cross-platform notes."
  Deliberately left `WORKLOG.md`'s own past entries and `siteready-plan.md` untouched — both are
  historical record (append-only / frozen respectively), not live documentation.
- Added a "Full docs site →" link at the top of README.md pointing at
  https://dkdev24.github.io/siteready/.

### Verification

- `npm run lint` passes.
- `grep` swept every `.md` file for "Design notes"/"Cross-platform notes" mentions after the cut to
  find stale in-repo cross-references, not just visually inspect the diff.

## 2026-09-10 — Voice Pass on Pitch Prose (no version bump)

**Date:** 2026-09-10

### Changes

- Daniel asked for a style pass. Scoped to the marketing/pitch prose drafted this session, not the
  engineering docs: README.md's intro + "Why use this" section, `docs/why.md`, and `docs/index.md`
  in full (it's entirely landing-page content). Left AGENTS.md/WORKLOG.md/NEXT_ACTIONS.md/HANDOFF.md
  and the technical reference docs (`install.md`/`cli-reference.md`/`architecture.md`) untouched,
  by explicit decision, since they carry the project's own established dense/technical convention
  rather than personal voice.
- Removed every em-dash and semicolon from the three files (Daniel's voice profile bans both,
  confirmed at 0.06 and near-zero per 1,000 words across his actual writing corpus). Converted each
  into a separate sentence, a plain connective (`but`/`so`/`and`), or a functional colon, checking
  colon density afterward against the displacement-check budget (~2 per 1,000 words) rather than
  just relocating the same tell onto a different mark. `docs/why.md` started at 14 em-dashes + 3
  semicolons + 11 colons and ended at 0 + 0 + 2.
- Also fixed one bold-first-bullet uniformity issue (all 4 GEO-comparison list items led with a
  bold label) and one middle-dot usage (`docs/index.md`'s footer links), both flagged by the same
  style-profile checklist as tells distinct from Daniel's real habits.
- No technical claims altered — every number, constraint, and example carried over verbatim;
  content was re-punctuated/re-sentenced, not rewritten for meaning.

### Verification

- `npm run lint` passes.
- Grepped each edited file for `—`, `;`, and `·` post-edit to confirm zero, not just visual
  inspection of the diff.

## v1.8.0 — Astro+Starlight / Cloudflare Pages Fixer: Five Gaps From Dogfooding docs-starlight

**Date:** 2026-09-11

Daniel ran `enhance` against the docs-starlight repo (real production Astro+Starlight docs
subdomain, no public API) some sessions back, then hand-fixed the gaps an ora.ai scan still flagged
(62 → 70, grade C → B). Asked this session to check that repo's fix commit and port whatever
generalizes back into `astro-starlight.js`/`cloudflare-pages.js`. Ported five of the eight; skipped
Organization JSON-LD `address`/`contactPoint` (real business data a fixer can't guess from
`astro.config.mjs`, unlike `name`/`url`/`sameAs` which already come from `starlight({ social })`)
and the separate near-miss-URL-redirect feature (from an earlier docs-starlight commit, not part of
the 62→70 gap set, and a bigger lift than the other five).

### Changes

- **`cloudflare-pages.js` middleware**: markdown negotiation now also fires on a known AI-bot
  User-Agent (`GPTBot`, `ClaudeBot`, `PerplexityBot`, etc.), not just `Accept: text/markdown` — most
  bots never send that header themselves. A markdown-preferring request that hits a path with no
  `.md` sibling now gets the `/404.md` mirror with a real 404 status instead of falling through to
  the HTML 404 page.
- **`astro-starlight.js` llms.txt split into a family**: `src/lib/llms-index.ts` (new) holds the
  shared section-grouping builder. `llms.txt` itself stays a full flat listing (every page, grouped
  by top-level content directory) as long as that fits under a 20,000-character threshold — this
  matters because `afdocs`' `llms-txt-coverage` check wants direct page links in `llms.txt` itself,
  not just pointers, and the fixture's baseline regressed from ~97 to 59 the first time this was
  tried with an unconditional split modeled directly on docs-starlight's (always-split) version.
  Past the threshold it falls back to a short nav index pointing at `llms-full.txt` (new, everything
  inline) and one dynamic `/<section>/llms.txt` per top-level content directory (new,
  `src/pages/[section]/llms.txt.ts` via `getStaticPaths` — one generic route, not N hardcoded
  per-section files like docs-starlight's manual version).
- **`astro-starlight.js` sitemap `<lastmod>`**: `src/lib/lastmod.ts` (new) walks `git log
  --name-status` once and maps content files to their latest commit date. `patchSitemapLastmod`
  wires `buildLastmodMap` into an *existing* bare `sitemap()` call's `serialize()` — skipped with a
  warning if the repo has no `@astrojs/sitemap` integration at all (Starlight's bundled sitemap
  generation doesn't expose a customization hook; this fixer won't guess at adding a new dependency)
  or if `sitemap()` already takes custom options (won't risk clobbering an existing `serialize()`).
- **`astro-starlight.js` NLWeb schema feed**: `schema-map.xml.ts` + `schema-feed.jsonl.ts` (new) —
  one `schema.org` `TechArticle` per doc page, JSON Lines, per the NLWeb Schema Feeds spec, with
  `dateModified` from the same `lastmod.ts`. A `schemamap:` directive pointing at it is added to
  `src/pages/robots.txt.ts` (new — Starlight sites commonly have no robots.txt at all; skipped with
  a warning if either a static `public/robots.txt` or a `src/pages/robots.txt.ts` already exists).
- All new llms.txt-family links are root-relative (not built from `astro.config`'s `site`) — the
  original single-file version already did this deliberately (see its inline comment) so the file
  keeps resolving under a preview deploy or the local test harness's `localhost` origin, unlike the
  configured production `site`. `robots.txt`/`schema-map.xml`/`schema-feed.jsonl` still use absolute
  `site`-based URLs, correctly, since the Sitemap directive and schema.org `url`/`@id` conventions
  require absolute URLs and aren't checked by `afdocs` today.
- Regenerated `examples/astro-starlight-cf-pages` and `examples/astro-cf-pages`'s checked-in
  `functions/_middleware.js` (and the Starlight fixture's `llms.txt.ts` + new files) to match, and
  extended `scripts/verify-loop.js`'s strip list for the new files so `verify-loop` actually
  exercises the new code paths.

### Verification

- `npm run lint` passes.
- `npm run verify-loop` passes for all three fixtures: `astro-starlight-cf-pages` afdocs score
  0 → 97 (A) — confirmed via a one-off debug script dumping the full per-check breakdown after
  catching and fixing the coverage regression above; `astro-cf-pages` and `nextjs-vercel`'s targeted
  checks (`http-status-codes`, `content-negotiation`) fail → pass as before.
- The example fixture has no `@astrojs/sitemap` integration, so the sitemap-lastmod path only
  exercises the "warn and skip" branch locally — the real docs-starlight repo (which does have an
  explicit `sitemap()` call) is where that wiring was verified against real content.

## v1.9.0 — `install-skill`: Install SKILL.md Into Claude Code, Codex CLI, and OpenCode

**Date:** 2026-09-11

Daniel wants npm package users to be able to install siteready's own `SKILL.md` into popular agent
tools via the CLI, not just Claude Code. Planned first (researched Codex CLI's and OpenCode's
current skill-discovery conventions via a subagent, since these evolve fast and guessing from
training data would've been unreliable), then implemented against that plan.

### Changes

- **`src/skill-install.js`** (new) — orchestrator. Resolves the running package's own root
  directory, reads its `SKILL.md` once, and dispatches to the requested agent installer(s). Warns
  if the resolved root looks like a temporary/npx cache path (`os.tmpdir()` or an `_npx` path
  segment), since a baked-in absolute path wouldn't survive that cache being evicted.
- **`src/installers/claude.js`** (new) — writes `.claude/skills/siteready/SKILL.md` (project) /
  `~/.claude/skills/siteready/SKILL.md` (`--global`) **verbatim**. Claude Code tells the agent its
  own skill's base directory at load time (a system-reminder), so `SKILL.md`'s literal
  `<skill-dir>` placeholder is left for Claude itself to resolve — no rewriting needed.
- **`src/installers/agents-skill.js`** (new) — shared by the `codex` and `opencode` agent ids, both
  of which discover skills at the same `.agents/skills/siteready/SKILL.md` (project) /
  `~/.agents/skills/siteready/SKILL.md` (`--global`) path (confirmed via research: OpenCode also
  reads `.claude/skills/` directly, but neither Codex nor OpenCode documents an equivalent to
  Claude Code's load-time base-directory signal, so the safer default is baking `<skill-dir>` into
  a real absolute path at install time instead of leaving it for the agent to resolve). Installing
  either `codex` or `opencode` installs both, since they share one file.
- **`src/cli.js`**: new `install-skill <agent...> [--global] [--force] [--uninstall]` subcommand,
  positional-args-then-flags parsing mirrored from the existing `compare` command. Reuses the same
  written/skipped/warnings reporting shape `enhance` already prints.
- **`package.json` `files` fix**: added `docs/` — it was missing entirely, so `SKILL.md`'s "More
  detail" links to `docs/architecture.md`/`docs/cli-reference.md` already 404'd for anyone who
  installed via npm instead of git-cloning the repo. Unrelated to `install-skill` itself but exposed
  by it (an installed skill is exactly the scenario that hits those links) — fixed alongside it
  rather than filing separately.
- **Installer contract documented** in `CONTRIBUTING.md` (new "Adding an agent skill installer"
  section, same `{ written, skipped, removed, warnings }` shape as a fixer, plus the
  bake-vs-leave-the-placeholder judgment call), `AGENTS.md`'s Key Paths table, and
  `docs/architecture.md`/`docs/cli-reference.md`.
- A ponytail-audit pass on the repo (unrelated to this feature, run earlier the same session) also
  landed: `src/report.js`/`compare.js`/`monitor.js`/`diff-report.js` each had a near-identical
  `write*Report` function (mkdir + write `.json` + write `.md`) — collapsed into one
  `writeJsonAndMarkdown` helper in `src/lib/write-report.js`. The audit's other finding (`--site-type
  api`/`application` behave identically to `auto`, no differentiation logic exists for either) was
  deliberately **not** applied — removing them would break a documented, already-released public CLI
  flag; left as-is per Daniel's call.

### Verification

- `npm run lint` and `npm run verify-loop` pass (all three fixtures).
- Manually verified `install-skill` end-to-end in a scratch directory: install/skip-if-exists/
  `--force`-overwrite/`--uninstall` for `claude`+`codex`+`opencode`, an unknown agent name rejected
  with the supported list, the Claude copy keeping all 16 `<skill-dir>` occurrences literal, the
  shared agents copy having zero left after baking, and the npx-cache warning firing under a
  simulated `_npx/<hash>/` path.
- Confirmed `writeReport`/`writeCompareReport` still produce identical output after the
  `writeJsonAndMarkdown` refactor.

### Deferred

- Cursor (`.cursor/rules/*.mdc`), Windsurf (`.windsurfrules`/`.windsurf/rules/`), and Aider (a flat
  conventions file, no directory convention at all) have no comparable skill-discovery namespace —
  intentionally not wired up; see `docs/architecture.md`'s design note.

---

## v1.10.0 — `scan-local` Command

**Date:** 2026-09-11

### Changes

- Daniel's prompt: `loop` already builds/serves a local repo checkout and tunnels it for hosted
  scanners with no public URL, but only as part of the full scan -> enhance -> rescan -> diff
  cycle. There was no way to run just the baseline scan against a repo before its first deployment.
- **`src/loop.js`**: added `runScanLocal(repoPath, opts)`, a sibling to `runLoop` that reuses the
  same `startScanTarget` helper (build -> serve -> optional Quick Tunnel -> scan -> stop) but skips
  `enhance`/rescan/diff entirely — one report out. Gates on `stack.platform` being one
  `startLocalServer` can run (`cloudflare-pages`/`vercel`) rather than `stack.supported`, since
  `supported` is `enhance`'s fixer-availability check and would wrongly reject, e.g., plain Astro
  without Starlight or any other framework on a supported platform with no fixer yet.
- **`src/cli.js`**: new `scan-local <repo-path> [options]` subcommand — same `--scanners`/
  `--sampling`/`--site-type`/`--port`/`--out` flags as `scan`/`loop`, same report-writing shape as
  `runScanCommand`. Help text, README quickstart, `docs/cli-reference.md`, and the `src/` key-paths
  comments in README updated alongside.

### Verification

- `npm run lint` and `npm run verify-loop` pass.
- Ran `node src/cli.js scan-local examples/astro-starlight-cf-pages` end-to-end: builds the
  fixture, starts a local Cloudflare Pages preview, scores afdocs 97/100, writes report.json/
  report.md — no public URL involved anywhere in the run.

---

## v1.10.1 — Rename `examples/` to `fixtures/`

**Date:** 2026-09-11

### Changes

- Daniel's prompt: are the three projects under `examples/` "before enhance" samples? No — they're
  checked in already-enhanced, and `scripts/verify-loop.js` reconstructs "before" on the fly in a
  temp copy by stripping each fixer's known output back out. Follow-up made the actual point: this
  reads as an internal CI/test-fixture directory, not user-facing example projects — confirmed by
  `package.json`'s `files` list never including it (it never ships to npm) and no scan/enhance/loop
  usage doc ever pointing a user at it.
- `git mv examples fixtures`, plus every path reference updated: `scripts/verify-loop.js`,
  README.md, AGENTS.md, CONTRIBUTING.md, NEXT_ACTIONS.md, docs/architecture.md, docs/why.md,
  docs/install.md, `.github/ISSUE_TEMPLATE/new-framework-fixer.md`, and each fixture's own
  README.md (`cd tools/siteready/examples/...` → `.../fixtures/...`). Each fixture's `package.json`
  `name` field (`examples-*` → `fixtures-*`, private/unpublished, only for local installs) and the
  matching two `name` fields in its `package-lock.json` updated to match.
- `siteready-plan.md` (frozen design doc) and this file's own past entries intentionally left
  referencing the old `examples/` path — historical record, not current state.

### Verification

- `npm run lint` and `npm run verify-loop` pass post-rename (all three fixtures, including the
  Next.js one after its `package.json`/`package-lock.json` name edit).
- `git status` confirmed clean renames (`R`/`RM`, no content diff beyond the `name` field edits) —
  no stray npm-lockfile version noise picked up along the way.

---

## v1.11.0 — Jekyll + GitHub Pages fixer

**Date:** 2026-09-11

Triggered by dogfooding `enhance` against this repo's own `docs/` site (published via GitHub
Pages, Jekyll, `jekyll-theme-hacker`): it had no fixer at all — `detect-stack.js` only recognized
Astro/Next.js via a root `package.json`, and a classic GitHub Pages Jekyll site typically has none.

- `src/detect-stack.js`: added a Jekyll check that runs *before* the `package.json` branch and
  short-circuits independently of it — a Jekyll site needs no `package.json`, and a repo can have
  an unrelated one at its root (this repo's own CLI `package.json`, sitting next to `docs/`'s
  Jekyll site, is exactly that case). Looks for `_config.yml` at the repo root or `/docs` (GitHub
  Pages' two supported source locations) and returns a new `siteRoot` field pointing at whichever
  one has it.
- `src/enhance.js`: now resolves `stack.siteRoot ?? resolved` and passes that to both fixers,
  instead of always the repo root — additive, existing Astro/Next.js fixers still get the repo
  root exactly as before since they never set `siteRoot`.
- `src/fixers/jekyll.js` (new framework fixer): declares `jekyll-sitemap` + `jekyll-seo-tag` in
  `_config.yml`'s `plugins:` list (both are in GitHub Pages' native-build plugin whitelist, no
  Gemfile needed) via a small regex-based list editor, not a real YAML parser (`ponytail:` comment
  marks the ceiling — ✅ block list, flow list, and no-`plugins:`-key cases, ❌ inline comments on
  the same line as an entry). Also writes `_includes/head-custom.html` with `{% seo %}` (the
  extension point every `github.com/pages-themes/*` theme includes from its own `head.html`,
  documented as the way to add `<head>` content without overriding the whole layout), `404.md`
  (real 404 status via Jekyll's `permalink: /404.html` front matter, short recovery body), a
  permissive `robots.txt`, and an `llms.txt` stub seeded from `_config.yml`'s `title`/`description`
  (warns that the "when to use this" section stays manual — same call as NEXT_ACTIONS.md #3 for
  every other fixer).
- `src/platforms/github-pages.js` (new platform fixer): writes nothing — GitHub Pages' classic
  build is purely static, no request-header branching available the way Cloudflare Pages Functions
  or Vercel middleware provide it, so `markdown-negotiation-vary` is structurally unfixable there.
  Exists only so `enhance`'s warning list says so explicitly instead of the check silently staying
  broken.
- Registered both in `src/enhance.js`'s `FRAMEWORK_FIXERS`/`PLATFORM_FIXERS`, updated the
  "supports X" text in `src/cli.js --help` and `detect-stack.js`'s unsupported-combo message, and
  `package.json`'s npm description.

**Follow-up same session, prompted by a direct question, then reverted:** the site's docs pages
are already markdown pre-render — asked whether that could feed the markdown-negotiation checks.
Two different checks turned out to need two different answers. afdocs' `markdown-negotiation-vary`/
is-agentic's same-named check are Accept-header-on-the-same-URL negotiation, structurally
impossible on GitHub Pages (no header/redirect control at the CDN edge, true for both the classic
branch build and an Actions-based one) — stays an accepted gap.

afdocs' separate `markdown-url-support` check (`GET /page.md` returns markdown) *is* pure static
file serving, so a first pass built `mirrorMarkdownSiblings()`: Jekyll only converts a file with
YAML front matter; front-matter-less, it's copied verbatim via `Jekyll::StaticFile`. A front-
mattered page's own output goes to `<slug>.html`, never `<slug>.md`, so renaming the source to
`<slug>.markdown` (equally "convertible" in Jekyll's default `markdown_ext` list, same HTML output)
frees the `.md` filename for a static copy of the raw body. Mechanism verified against documented
Jekyll `Convertible`/front-matter behavior rather than an actual local build — this machine's
system Ruby (2.6.10) is too old for a current `jekyll` gem (`rouge` needs Ruby ≥2.7) and standing
up a second Ruby just to confirm well-established behavior wasn't worth it.

**Reverted after Daniel pushed back**: this turns one file into two (`<slug>.markdown` +
`<slug>.md`) that must stay byte-identical apart from front matter, and the fixer's own
idempotency check (skip once the `.md` has no front matter) never re-synced them — editing the
`.markdown` source and forgetting to re-run `enhance` silently drifts the two out of sync, and nothing
would have caught it. Presented three options (regenerate-on-enhance + a CI drift check;
migrate GitHub Pages to an Actions build so the mirror is generated fresh every deploy, never
hand-maintained; or drop it). Daniel chose to drop it — not worth ongoing maintenance risk for one
check on a 7-page docs site. `git mv`'d every `<slug>.markdown` back to `<slug>.md` (restores the
original tracked content exactly — confirmed via `git diff`), removed `mirrorMarkdownSiblings()`
and the `readdir` import from `jekyll.js`, and left a one-line warning in `applyJekyllFixes()`
explaining the check is a deliberately accepted gap so a future session doesn't retry it blind.

### Verification

- `node src/cli.js enhance .` against this repo: detected `jekyll + github-pages`, wrote
  `docs/_config.yml` (plugins added), `docs/_includes/head-custom.html`, `docs/404.md`,
  `docs/robots.txt`, `docs/llms.txt`.
- Re-ran `enhance .`: everything skipped as already-present — confirms idempotency per
  CONTRIBUTING.md's fixer-testing checklist.
- `npm run lint` passes; `git diff --stat docs/` after the mirror revert shows only `_config.yml`
  changed among originally-tracked files — every page's content matches its pre-session commit.
- **Not yet verified live**: these files are only in the local working tree, not pushed/rebuilt/
  rescanned against `https://dkdev24.github.io/siteready/` yet — see NEXT_ACTIONS.md #17.

---

## 2026-09-11 — Quick Tunnel investigation for #19 (no version bump)

Tried to test whether #19's is-agentic "could not fetch homepage" failures are actually about
subfolder URLs: proxy the live site's `/siteready/*` path back to a local domain-root server (a
small Node `http` proxy, conditional-prefixing so Jekyll's baked-in absolute `/siteready/...`
asset links don't get double-prefixed — verified this piece works standalone), then use
`src/lib/tunnel.js`'s existing Quick Tunnel to make that local server internet-reachable for
is-agentic to scan.

Never got far enough to test the actual hypothesis: the Quick Tunnel itself failed to become
reachable 17 times in a row (3 in this session's own sandbox, 3 in Daniel's own terminal, 8 more
at `SITEREADY_TUNNEL_ATTEMPTS=8`). Traced it with `cloudflared --loglevel debug`: the QUIC/HTTP2
control channel to Cloudflare's tunnel infra is fully healthy every time (precheck all green,
tunnel registers in ~5s) — the failure is DNS resolution for each freshly-minted random
`*.trycloudflare.com` hostname specifically, matching `tunnel.js`'s own pre-existing documented
failure mode (`ENOTFOUND`) but at a far higher rate than that comment describes. Not a bug in the
proxy or a network/firewall block (confirmed: DNS resolves fine for `trycloudflare.com` itself,
TCP to the tunnel infra is open, `api.trycloudflare.com` reachable) — just Quick Tunnel DNS
propagation being unreliable on this day/network for reasons outside our control.

Daniel's call: drop it rather than keep burning retries against an infra issue we can't fix. #19
(is-agentic's homepage-fetch failures) stays open and unexplained — the subfolder theory is
neither confirmed nor ruled out. Revisit only if a future session has a working Quick Tunnel to
test with. No code changed this session (the proxy script was a scratch/throwaway, never added to
`src/`).

## v1.12.0 — Generic static-server fallback + Netlify fixer (#20, #21)

**Date:** 2026-09-12

Goal, set by Daniel this session: siteready should aim to support as many framework/platform
combinations as possible without ever requiring a new account or authentication — filed as
NEXT_ACTIONS.md #20-#24. This entry ships the first two.

### #20 — Generic static-file local-server fallback

`lib/local-server.js` previously threw for any platform besides `cloudflare-pages` (`wrangler
pages dev`) and `vercel` (`next start`) — one bespoke runner per platform. Most deploy targets are
just "serve a static directory over HTTP" with no platform runtime to emulate, so added one
generic fallback instead: an in-process `node:http` static file server (no new dependency, no npx
download, no account) for `distDir`. cloudflare-pages/vercel keep their existing bespoke runners
since their platform runtime (Pages Functions, Edge Middleware) actually matters.

Path-traversal handling verified two ways: (1) `fetch()`-based dot-segment requests never reach
the server as an escape attempt at all — WHATWG URL parsing collapses `..` at the root boundary
during URL construction; (2) a raw-socket request with a literal `GET /../secret.txt` in the
request line (bypassing any client-side normalization) still resolves under the served root once
passed through `path.join`, confirmed via a scratch script placing a `secret.txt` one directory
above `distDir` and getting 404, not the file's contents. The `startsWith(root)` check in the code
is defense-in-depth on top of that, not the only thing preventing escape.

`loop.js`'s `runScanLocal` platform guard widened from `cloudflare-pages`/`vercel` only to also
admit `netlify` (the one additional value `detect-stack.js` can currently return — Jekyll/
github-pages is deliberately excluded, its build isn't an npm project so `ensureInstalled`/
`buildSite` don't apply to it).

### #21 — Netlify fixer + platform module

`detect-stack.js` already detected `netlify.toml` but dead-ended at "no fixer" for every
framework. Added `src/platforms/netlify.js` (`applyNetlifyFixes`), mirroring the existing
Cloudflare Pages Functions / Vercel Proxy `.md`-negotiation fixers: writes
`netlify/edge-functions/markdown-negotiation.js`, serving the framework fixer's `.md` sibling on
`Accept: text/markdown` or a known AI-bot User-Agent, falling back to a `/404.md` mirror instead of
the HTML 404. Uses Netlify's in-file `export const config = { path: '/*' }` convention rather than
a `netlify.toml` edit, so there's nothing else to skip/merge. Recursion into itself on the internal
`.md` self-fetch is a non-issue for the same reason it already was for the Vercel fixer: the
self-fetch carries neither the triggering `Accept` header nor a bot User-Agent, so the re-entrant
invocation just takes the pass-through branch.

Wired into `enhance.js`'s `PLATFORM_FIXERS` map and `detect-stack.js`'s `supported` matrix —
astro/astro-starlight + netlify and nextjs + netlify are now both supported, alongside their
existing cloudflare-pages/vercel pairings. The framework fixers (`astro.js`, `astro-starlight.js`,
`nextjs.js`) needed zero changes — confirmed platform-agnostic already, matching CONTRIBUTING.md's
framework/platform axis split.

**Verified:** a synthetic temp repo (`package.json` with an `astro` dep + a `netlify.toml`)
detects as `{framework: astro, platform: netlify, supported: true}`; `enhance()` on it writes the
astro framework fixer's files plus the new edge function; a second `enhance()` run skips all three
(idempotent, nothing clobbered). `npm run verify-loop` still passes for both existing fixtures
(astro-starlight-cf-pages, nextjs-vercel) — no regression on the bespoke-runner path.

Netlify's own CLI (`netlify dev`/`netlify link`) is never invoked anywhere in this — local preview
for a Netlify-platform target rides #20's generic static server, and the fixer itself only writes
files. Zero new accounts or auth introduced, per this session's stated goal.

Remaining toward that goal: NEXT_ACTIONS.md #22 (GitLab Pages platform module), #23 (additional
static-site-generator framework fixers), #24 (document the no-account boundary as an explicit
acceptance test in CONTRIBUTING.md).

## v1.13.0 — GitLab Pages platform module (#22)

**Date:** 2026-09-12

Third step toward the "as many framework/platform combos as possible, zero new accounts" goal
(#20-#24).

`detect-stack.js` gained `hasGitlabPagesJob()`: checks for `.gitlab-ci.yml` and a naive top-level
`pages:` job-key regex (no YAML parse dependency — matches the existing style of every other
platform signal in this file, which are all existence-based, not content-validated). This is
plugged in at two points:

- The npm-ecosystem branch, as another explicit platform signal alongside `wrangler.toml`/
  `vercel.json`/`netlify.toml`, ahead of the "no config file" defaults — so an Astro (or Astro +
  Starlight) repo with a GitLab Pages job now detects `platform: "gitlab-pages"` instead of
  falling through to the Cloudflare Pages default.
- The Jekyll early-return branch, replacing the previously hardcoded `platform: "github-pages"`
  with a check: `hasGitlabPagesJob(repoPath) ? "gitlab-pages" : "github-pages"`.

New `src/platforms/gitlab-pages.js` (`applyGitlabPagesFixes`) mirrors `github-pages.js` exactly —
GitLab Pages is purely static hosting like GitHub Pages (no Edge Functions/Middleware
equivalent), so the platform fixer writes nothing and only emits a warning naming the one check
(markdown-negotiation-vary) a static host structurally can't pass. Wired into `enhance.js`'s
`PLATFORM_FIXERS` map; `detect-stack.js`'s `supported` matrix extended to include
astro/astro-starlight + gitlab-pages (Next.js was deliberately left out of the gitlab-pages
pairing — it needs Vercel/Netlify's Edge Middleware runtime, which a static host has no equivalent
for).

`loop.js`'s `runScanLocal` guard changed shape: it previously allowlisted specific platform
strings (`cloudflare-pages`, `vercel`, `netlify`), which meant every new platform value
`detect-stack.js` could return needed a matching edit here too. Replaced with the actual
constraint — reject when `stack.framework === "jekyll"` (its build is Ruby/bundler, not `npm run
build`, so `ensureInstalled`/`buildSite` don't apply regardless of which Pages host it resolves
to) — plus a check that some platform was detected at all. This is a generic fix: gitlab-pages
(and any future platform `detect-stack.js` learns) rides `scan-local` automatically, no allowlist
edit needed.

**Verified:** `detectStack()` against 5 synthetic repos — astro + `.gitlab-ci.yml` with a `pages:`
job (→ `gitlab-pages`), astro + an unrelated `.gitlab-ci.yml` with no `pages:` job (→ falls through
to `cloudflare-pages` default, confirming the regex doesn't over-match), astro with no platform
config at all (→ `cloudflare-pages`, unchanged), jekyll + `.gitlab-ci.yml` pages job (→
`gitlab-pages`), and jekyll with no `.gitlab-ci.yml` (→ `github-pages`, unchanged — the pre-existing
default). `enhance()` on the astro+gitlab-pages synthetic repo is idempotent (framework fixer
writes files, platform fixer only warns, second run skips everything). `runScanLocal` against the
jekyll+gitlab-pages synthetic repo throws the expected "doesn't support Jekyll yet" error rather
than attempting an npm build. `npm run verify-loop` still green on both existing fixtures.

Remaining toward the goal: NEXT_ACTIONS.md #23 (additional static-site-generator framework
fixers), #24 (document the no-account boundary as an explicit acceptance test in
CONTRIBUTING.md).

---

## 2026-09-12 — Quick Tunnel reliability, round two (no version bump)

Follow-up to the 2026-09-11 Quick Tunnel investigation for #19 (17/17 failures, written off as
transient). Daniel asked to retest whether that was a one-day outage or a real problem.

First check: a bare `cloudflared tunnel --url` against a throwaway local server worked cleanly —
DNS resolved immediately, `curl` got 200 on the first try. Looked like yesterday's failure really
was transient.

Then re-ran the actual #19 investigation (subfolder-proxy: serve `dkdev24.github.io/siteready/*`
at local domain-root via a small `node:http` proxy, tunnel it, scan the tunnel URL to test whether
is-agentic's "could not fetch homepage" is a subfolder-URL problem) — and it failed again, 3/3 then
8/8 via `tunnel.js`'s own retry logic (`SITEREADY_TUNNEL_ATTEMPTS=8`). Same failure shape as
yesterday: `waitForReachable` (`src/lib/tunnel.js:149`) times out, `fetch` throwing `ENOTFOUND` for
the freshly-minted `*.trycloudflare.com` hostname.

Daniel noticed a real pattern worth chasing: every *manual* check (a bare `cloudflared` + one curl
or browser hit) succeeded; every *scripted* multi-attempt run failed outright. Investigated rather
than dismissing it as coincidence:

- Raced `curl` against Node's `fetch()` against the identical URL at the identical moments (5 fresh
  tunnels × 10 paired checks). Zero divergence — both always failed together (`ENOTFOUND`) or
  succeeded together. Rules out `tunnel.js`'s choice of client as the cause.
- Raced the local (ISP) resolver against Cloudflare's own 1.1.1.1 and Google's 8.8.8.8 for the same
  freshly-minted hostname, polling every ~0.7s for 15s. The *public* resolvers flapped
  query-to-query for the whole window (resolved, then empty, then resolved again) — meaning
  Cloudflare's own anycast network disagrees with itself about whether a brand-new
  `*.trycloudflare.com` record exists yet. Rules out the local network/resolver/machine as the
  cause. This reframes the mechanism from "our polling is flaky" to "the record's global
  propagation is itself non-deterministic per query," which is consistent with — but sharper than —
  yesterday's "DNS propagation unreliable" conclusion.
- Checked whether `cloudflared`'s own "CONNECTIVITY PRE-CHECKS: Environment is healthy" banner (and
  its per-component "DNS Resolution: PASS" lines) could serve as a "wait for this, then it's safe"
  signal, per Daniel's suggestion. It can't: those DNS checks target Cloudflare's *internal*
  `region1/region2.v2.argotunnel.com` control-plane hostnames, not the tunnel's public
  `*.trycloudflare.com` URL. Confirmed directly — grepped this session's own captured `cloudflared`
  logs from the failed 5/5 batch above, and every single one shows a clean "Environment is healthy"
  precheck despite the public hostname never resolving. There is no `cloudflared`-emitted signal
  that the public URL is ready; `waitForReachable`'s own HTTP probe is the only real check.
- Separately hit Cloudflare's Quick Tunnel creation rate limit (HTTP 429, error 1015) after
  spinning up roughly 20 tunnels within about an hour across this session's retries plus Daniel's
  manual runs. A distinct failure mode from the DNS flap — it fails before a hostname is even
  issued. Not a bug, expected anti-abuse throttling; the fix is just to slow down and wait it out.

Daniel's counter-observation after the rate limit cleared: every time he manually watched for the
"tunnel created" banner and then opened the URL in a browser, it worked — never once failed. Not
fully reconciled by session end. Partial explanation: a human's natural delay between reading the
banner and acting lands past the flappiest part of the window (one resolver trace in this session
stabilized to consistent success by ~4s after the URL appeared). But that doesn't fully hold up
either — a separate batch of 5 scripted trials that each waited 6s before their first check still
got `ENOTFOUND` for the *entire* remaining test window on all 5, which a pure "propagation settles
by ~4-6s" model doesn't predict. Left as an open question rather than forcing a conclusion.

No code changed. #19's subfolder-URL hypothesis is still neither confirmed nor ruled out — blocked
on Quick Tunnel reachability a second time. NEXT_ACTIONS.md #19 updated with the full trace and the
concrete next test (single delayed check, repeated across several separately-created tunnels with
real gaps, to isolate "delay helps" from "some hostnames just never propagate in time").

## 2026-09-12 — Quick Tunnel reliability, round three: delay + real gaps (no version bump)

Ran the exact test this session's earlier entry proposed: 6 separately-created Quick Tunnels, each
spaced 4 minutes apart (to stay clear of the ~20/hour creation rate limit), each doing exactly ONE
probe 7s after its URL was printed — no polling, no retry loop, just the single delayed check.
Script: scratchpad `tunnel-delay-test.mjs` (throwaway, not committed).

Result: **6/6 succeeded**, first-try 200s, probe latency 839-997ms each.

This isolates the variable the previous entry's "5 scripted checks, all failed" batch left
confounded: that batch's 5 tunnels were created back-to-back with no real gap between them. This
batch's 6 tunnels, spaced 4 minutes apart, all worked with a plain fixed delay. So "delay before
first check" was never the missing piece — **spacing between tunnel *creations*** is. Rapid
back-to-back tunnel creation (whether or not it crosses the hard 429 rate limit) appears to degrade
DNS propagation reliability for the hostnames issued during that burst; tunnels created with real
gaps between them propagate cleanly and quickly.

Practical implication for `tunnel.js`: its retry loop (`DEFAULT_ATTEMPTS = 3`) already creates
fresh tunnels back-to-back on failure — which, per this finding, is close to the worst-case pattern
for propagation reliability, not a neutral retry. A next-session candidate: space retry attempts
apart (a cooldown between a failed attempt's teardown and the next `startTunnelOnce`) rather than
firing the next one immediately. Not implemented this session — this run was 6/6 clean and doesn't
by itself prove the fix, it only explains why the earlier back-to-back batch failed outright. Filed
as NEXT_ACTIONS.md #19 follow-up rather than shipped speculatively.

## 2026-09-12 — Quick Tunnel retry cooldown didn't hold up; min-gap guard + rescan-local instead (no version bump yet)

Followed up on round three's candidate fix: added a 10s `RETRY_COOLDOWN_MS` between `tunnel.js`
retry attempts, then re-ran the actual #19 subfolder-proxy scan to verify. It failed 3/3 attempts
again, same `ENOTFOUND`-shaped `fetch failed` — 10s clearly isn't a real gap compared to the 4min
spacing that gave 6/6 in round three. Only two real data points exist (10s: fails, 4min: works),
with nothing in between tested.

Asked Daniel how to proceed rather than guess at a magic cooldown number. His answer reframed the
fix at the right altitude: `loop`'s baseline-scan-then-re-scan is the actual back-to-back pattern
that matters (two `startTunnel` calls seconds apart within one process), and it shouldn't be forced
through automatically — the loop needs a real gap (e.g. a human reviewing the report and the
enhancer's diff) between the two tunnels, which means running the steps as separate commands rather
than one single-shot `loop` invocation. He also asked for a specific, clear error when tunnels are
created too close together, instead of the generic multi-attempt `ENOTFOUND` cascade.

Shipped:
- `src/lib/tunnel.js`: replaced the (now-disproven) inter-attempt cooldown with a persisted
  min-gap guard. Last tunnel creation time is written to a small state file in `os.tmpdir()`
  (`siteready-tunnel-state.json`) so the check works across separate CLI invocations, not just
  within one process. `startTunnel()` now refuses to open a new tunnel — with a specific, actionable
  error naming how long to wait — if the last one was created under `MIN_GAP_MS` (2 minutes) ago,
  whether that prior tunnel came from this run or an earlier `siteready` command. Verified: two
  back-to-back `startTunnel()` calls against an unroutable port — the second is rejected in ~1ms by
  the guard, not by another real network attempt.
- `src/loop.js`: `runLoop` now prints a warning up front when a hosted scanner needs a tunnel,
  naming the back-to-back risk and pointing at the split-command alternative below.
- New `rescan-local` CLI command (`src/cli.js`), scan-local's counterpart to `rescan` — re-runs a
  baseline report's scanners against a fresh local build and writes a diff report, needing only one
  Quick Tunnel. Lets the reliable workflow for hosted scanners actually exist: `scan-local` →
  `enhance` → (human reviews) → `rescan-local`, each a separate command with a natural gap between
  the two tunnel-needing steps, instead of `loop`'s forced single-shot back-to-back pair. Also covers
  Daniel's other named case: an initial scan against an already-public URL needs no tunnel at all
  (`afdocs`/`is-agentic`/`ora` all reach a public URL directly), so only the local `rescan-local`
  step ever needs one.
- Help text (`siteready -h`) updated for both the new command and the `loop`/tunnel spacing caveat.

Verified: `npm run verify-loop` green (no regression — the fixtures don't use hosted scanners, so
the tunnel path isn't exercised there); `rescan-local` run manually against `fixtures/astro-cf-pages`
end-to-end (scan-local baseline → rescan-local → diff-report, correct 0→0 delta). The min-gap guard
itself is unit-verified as above; not re-verified against a real successful `is-agentic` scan this
session (would need to wait out Cloudflare's per-IP rate limit after this session's tunnel-heavy
testing) — that's the natural next-session check once #19's subfolder hypothesis is revisited.

Daniel then asked how confident we actually are in `MIN_GAP_MS = 2min` (only tested points are 10s-fails
and 4min-works, nothing between) and what the guard does as usage approaches the ~20/hour rate limit.
Answer: we can't be fully sure either — Cloudflare publishes no SLA for Quick Tunnel DNS propagation or
the exact creation-rate limit, both are empirically observed on our own network path only. Reframed the
guard's role accordingly rather than pretending 2min is proven: it's a known-bad-zone filter (below it,
direct evidence of failure), not a guarantee above it — `waitForReachable` still does the real check every
time, so an insufficient gap still surfaces as an honest failure, never a false success.

While reasoning through this, found and fixed a real inconsistency: the retry loop's attempts 2/3 were
firing back-to-back with *zero* gap whenever the failure was the reachability-timeout kind — worse than
the 10s cooldown already shown to fail 3/3. Tagged that specific failure (`err.reachabilityFlap`) in
`waitForReachable` and made the retry loop abort immediately on it instead of burning attempts into a
pattern we already have direct evidence doesn't recover. Also added a lightweight rolling tunnel-count
tracker (same `os.tmpdir()` state file) that warns — doesn't block, since the real threshold is unknown —
once 15+ tunnels have been created in the trailing hour, so a 429 reads as an expected warning rather than
a surprise.

Offered Daniel a real bisection study (test several intermediate gap durations with enough trials each to
get a measured success-rate curve) to replace the 2min guess with data. Declined — ship the current
honest-uncertainty guard as-is; Quick Tunnel's explicit best-effort/no-SLA nature makes chasing tighter
precision low value. Verified: back-to-back `startTunnel()` calls against an unroutable port still
correctly abort attempt 1 immediately on the flap tag (no wasted attempts 2/3) and the second call is
still rejected by the gap guard; `npm run verify-loop` green.

Not committed/tagged/published this session — working tree has the changes, pending review.

## 2026-09-12 — Removed the `loop` command entirely (no version bump yet)

Follow-up to the min-gap-guard work above. Daniel's call: since `loop`'s whole reason for existing —
chaining baseline-scan → enhance → re-scan → diff-report into one automatic shot — is exactly the
back-to-back-tunnel pattern this session spent most of its time proving unreliable, remove the
command outright rather than keep it around as a footgun. No deprecation needed — no real users yet.

Removed:
- `runLoop` from `src/loop.js` (kept `runScanLocal`, `startScanTarget`, `HOSTED_SCANNERS` — those
  back the still-existing `scan-local`/`rescan-local` commands and have no back-to-back-tunnel
  problem on their own).
- The `loop` CLI command from `src/cli.js` (`runLoopCommand`, its dispatch entry, its `--help` text)
  and the `loop` npm script from `package.json`. Folded its Quick Tunnel explanation into
  `scan-local`/`rescan-local`'s own help text instead of losing it.
- Every `loop` reference across README.md, docs/ (index, why, architecture, cli-reference),
  CONTRIBUTING.md, AGENTS.md, SKILL.md, and code comments (tunnel.js, scan.js, monitor.js,
  local-server.js) — replaced with `scan-local`/`enhance`/`rescan-local` as the three-step
  equivalent, run as separate commands so a real gap naturally falls between the two tunnel-needing
  steps. SKILL.md got the most substantial rewrite (it's the agent-facing adapter): its decision
  table, command list, and "what to tell the user" guidance now point at the three-step sequence
  and explain *why* `loop` doesn't exist anymore, instead of silently dropping a row.
- `scripts/verify-loop.js` (still named that — it verifies the same "does the fixer actually work"
  property, just not via `loop` anymore) now composes `runScanLocal` (baseline) → `enhance` →
  `runScanLocal` (rescan) → `buildDiffReport` directly instead of calling `runLoop`. Same fixtures,
  same assertions, same CI hook (`npm run verify-loop`, unchanged in `.github/workflows/ci.yml`).

Verified: `npm run verify-loop` green with the rewritten script (all three fixtures still show the
expected before/after check flips); `siteready --help` no longer lists `loop`; running
`node src/cli.js loop .` now falls through to the default `scan` command treating "loop" as a URL
(same as any other unrecognized word — expected, not a special-cased error).

Not committed/tagged/published this session — working tree has the changes, pending review, same as
the min-gap-guard work above.

## v1.14.0 — Quick Tunnel min-gap guard + `loop` command removed

Combines the two entries directly above into one release: the persisted min-gap guard / rate-limit
warning / reachability-flap-abort fix in `src/lib/tunnel.js`, the new `rescan-local` CLI command,
and the full removal of `loop` (command, function, npm script, and every doc/comment reference —
replaced with the `scan-local` → `enhance` → `rescan-local` three-step sequence throughout README.md,
docs/, SKILL.md, AGENTS.md, CONTRIBUTING.md, and `scripts/verify-loop.js`). Minor bump (removes and
adds CLI surface, no deprecation needed — no real users yet). Verified: `npm run verify-loop` green,
`node scripts/check-syntax.js` clean. Committed, tagged, pushed, released on GitHub, published to npm.

## 2026-09-12 — min-gap guard verified against a real is-agentic scan; DNS flap still recurring at 4min (no version bump)

Set out to verify `tunnel.js`'s min-gap guard (v1.14.0) end to end against a real `is-agentic`
invocation, using this repo's own Jekyll docs site as the local target — `scan-local` can't drive
this itself (Jekyll is excluded from its npm-build assumption, see `loop.js`), so `docs/` was built
directly: system Ruby was too old for current Jekyll (2.6.10, needs ≥2.7), Homebrew already had
Ruby 3.4.4 installed, `gem install --user-install jekyll jekyll-sitemap jekyll-seo-tag
jekyll-theme-hacker` against that Ruby plus a plain `jekyll build` produced a real `docs/_site`
(now gitignored). Note: the local build has no `layout:` front matter and GitHub Pages' hosted
build auto-applies one via a `jekyll-default-layout`-equivalent plugin that isn't present locally —
so the local render is bare content, not a byte-match for the deployed site; fine for exercising the
tunnel/guard mechanism, not a substitute for #19's fixer-parity question.

Drove `startLocalServer` + `startTunnel` + `scanTarget(["is-agentic"])` directly (same calls
`loop.js` makes) from a scratch script. Confirmed the guard mechanics precisely as designed:
- State is written by `recordTunnelCreated()` right after the gap check passes, *before* the
  attempt loop — so a tunnel creation that goes on to fail the DNS-flap check still counts against
  the next gap. First real attempt (no prior state) failed on the known DNS-flap signature; an
  immediate second call was correctly refused ("created 62s ago, under the 2min minimum gap")
  with an accurate remaining-wait figure.
- Waited out a real ~2min gap and a real ~4min gap (the exact spacing round one found 6/6 reliable)
  and retried for real each time: **both also hit the identical DNS-flap failure** (`did not become
  reachable within 30000ms`), for 3/3 real attempts today, none of which completed an actual
  `is-agentic` scan.

This doesn't call the guard's logic into question — it did exactly what it's documented to do — but
it's a data point against the MIN_GAP_MS=2min threshold (already labeled "an honest known-bad-zone
filter, not a proven-safe threshold") and against round one's 4min-is-reliable finding: today, 4min
wasn't enough either. Possibly today's per-machine tunnel-creation history (many tunnels already
spun up earlier in the day, across sessions) is degrading things beyond what spacing alone fixes;
not isolated. Stopped after 3 real attempts rather than keep spending Cloudflare's per-IP tunnel
quota chasing it (Daniel's standing call from round three: don't force this).

Net: no code change. `docs/_site` removed from the working tree, `docs/_site/` added to
`.gitignore` (was untracked). #19's subfolder-URL hypothesis untouched this session — needs its own
tunnel budget once the network is behaving, see NEXT_ACTIONS.md #19.

## 2026-09-12 — min-gap guard was solving the wrong problem; removed, reachability timeout raised instead (no version bump yet)

Daniel ran 5 Quick Tunnels back-to-back (each well under 30s apart) by hand and verified every one
reachable in a browser right after cloudflared's own "DNS ready" message — flatly contradicting the
v1.14.0 min-gap guard's premise (that tunnels created close together fail) and this session's own
"3/3 failed even at a real 4min gap" result immediately above. Investigated instead of trusting
either result at face value.

Root cause, measured directly: polled `dig @1.1.1.1` once a second right after cloudflared's
"Registered tunnel connection" log line. One run took **19s** to resolve, then worked instantly.
Reran the same probe minutes later on a fresh tunnel: resolved in **~5s**. This is per-hostname DNS
propagation variance — each Quick Tunnel gets an independent random `*.trycloudflare.com` hostname
with no shared DNS state with any previous tunnel, so there is no mechanism by which spacing *between
tunnel creations* could affect any single hostname's own propagation delay. The two data points that
originally justified `MIN_GAP_MS` (10s gap → 3/3 fail, 4min gap → 6/6 success, see "round three")
were confounded: the 4min-gap test used "a single delayed probe," i.e. it also waited longer *after
creation before checking* — which is the variable that actually matters, not the gap since the prior
tunnel. Confirmed via reproduction with the exact pinned `cloudflared@0.7.3`-resolved binary and
separately with Daniel's own Homebrew `cloudflared` (2026.9.1): both showed the same wide, erratic
propagation-delay variance (some runs resolving in ~5-19s, some still unresolved past 60s), unrelated
to inter-tunnel spacing.

Fix in `src/lib/tunnel.js`: removed `MIN_GAP_MS`, the pre-creation gap-refusal check,
`msSinceLastTunnelCreated()`, and the special-cased `reachabilityFlap` early-abort in the retry loop
(that early-abort was itself built on the same wrong premise — "immediate retry doesn't help" was
actually "immediate retry with the same undersized 30s timeout doesn't help"). Replaced
`waitForReachable`'s 30s timeout with a dedicated `REACHABILITY_TIMEOUT_MS = 60_000`, based on the
measured 19s data point plus margin. The retry loop now just retries with a fresh tunnel/fresh random
hostname on any failure, uniformly — no special-casing. The separate, real per-IP creation rate limit
(~20/hour, HTTP 429/1015) is untouched — `recordTunnelCreated()`/`recentTunnelCountForWarning()` stay,
since that's a genuinely different, frequency-based phenomenon with real evidence behind it (round
two), not the propagation-delay issue this session was actually chasing.

Honest limit of this fix: Quick Tunnels remain Cloudflare's own explicitly-best-effort, no-SLA
infrastructure — 60s is a better-informed budget, not a guarantee. A same-session re-verification
attempt (3 attempts × 60s against the Jekyll docs target) still failed all 3, most likely because this
session alone had created on the order of 15-20 real tunnels in under an hour by that point (this
investigation's own reproduction loops included) — plausibly into the same real per-IP rate-limit
territory `recentTunnelCountForWarning` already warns about, which degrades routing/propagation
before it hard-rejects with a 429. Not conflated with the fix above: that's a volume/quota effect on
a busy testing session, not evidence the min-gap removal or the raised timeout is wrong.

Verified: `node scripts/check-syntax.js` clean, `npm run verify-loop` green (afdocs-only path,
doesn't exercise tunnel.js, but confirms no regression elsewhere). `SKILL.md`'s tunnel-failure
guidance updated to match (no more "2-minute minimum gap" instruction to relay to users). Not
committed yet — working tree has the change, pending review.

## 2026-09-12 — #19 resolved: precheck-gated tunnel probing + subfolder-URL bug confirmed (no version bump)

Picked #19 back up (`is-agentic` "could not fetch homepage" against
`dkdev24.github.io/siteready/`) via the subfolder-proxy test that had been blocked on Quick Tunnel
reachability for days: serve `dkdev24.github.io/siteready/*` at local domain-root through a small
`node:http` proxy (strips the baked-in `/siteready` prefix from HTML/CSS so root-relative asset
links resolve), tunnel that local server, scan the tunnel URL with `is-agentic`.

First attempt against the *current* `tunnel.js` (post "min-gap guard was solving the wrong problem")
still failed 3/3 even with a clean quota (0 tunnels used in the trailing hour) and the raised 60s
`REACHABILITY_TIMEOUT_MS` — all three freshly-minted hostnames stayed `000`/unresolvable for minutes
afterward, not just slow.

Daniel identified the actual bug: `cloudflared`'s "precheck complete hard_fail=false" line (end of
its own CONNECTIVITY PRE-CHECKS block) reliably means the tunnel is safe to probe — every manual
check he'd done that waited for that line succeeded immediately, no exceptions. This directly
contradicts the "round two" conclusion (2026-09-12 earlier) that the precheck banner was unrelated
to public-hostname reachability. Re-examined that conclusion rather than dismissing the new claim:
"round two"'s own failing batches had already started polling the public URL before the precheck
line appeared, so a precheck line that was long since true by the time logs were grepped after the
fact doesn't rule out the hostname having been poisoned by that earlier premature polling. The two
findings aren't actually in conflict once the timing is accounted for.

Tested directly: a scratch script that spawns `cloudflared` itself, watches its combined
stdout/stderr for the tunnel URL, does **zero** fetches until the precheck line appears, then makes
exactly one fetch. Result: URL printed at 4.6s, precheck complete at 10.9s, first fetch got `200` at
12.1s — reachable on the very first try. Ran the actual #19 `is-agentic` scan through this path:
clean `70/100 (C)` result, zero "could not fetch homepage" errors on any check (`json-ld`,
`metadata-completeness`, `org-schema-completeness`, `agent-friendly-404`, etc. all ran normally).
This **confirms #19's subfolder-URL hypothesis**: `is-agentic`'s homepage-fetch breaks specifically
on a non-root path. Scanner-side bug, not something `enhance` can act on (nothing controls what path
a site is deployed under) — closing #19 as understood, not as fixed-in-siteready.

Shipped the fix in `src/lib/tunnel.js`: new `waitForPrecheck()` (watches the buffered `cloudflared`
output for `PRECHECK_RE`, times out silently after `READY_TIMEOUT_MS` rather than throwing, so an
unrecognized future log format just loses the head start instead of breaking tunnels outright),
called between `waitForTunnelUrl()` and `waitForReachable()` in `startTunnelOnce()`. Verified against
the real `startTunnel()` path (not the scratch bypass): succeeded on attempt 1/3, same clean
`is-agentic` result. `npm run lint` and `npm run verify-loop` both green.

Committed as `d1fed70` (tunnel fix + doc updates for #19), followed by `5d21ed1` (correcting
`architecture.md`/`SKILL.md` passages that still described the reverted min-gap guard as current
behavior).

## 2026-09-12 — Restored the `loop` command (no version bump)

Daniel's read: since the precheck fix above makes two Quick Tunnels opened back-to-back no less
reliable than one, the actual reason `loop` was removed no longer holds — restore it as an opt-in
single-shot convenience (`scan-local` → `enhance` → `rescan-local` chained with no review step in
between), alongside the three-separate-commands path as the still-recommended default.

Restored `runLoop()` in `src/loop.js` (same shape as before removal: baseline scan, `enhance`,
re-scan, `buildDiffReport`, using `stack.supported` rather than `runScanLocal`'s plain
`stack.platform` check since a rescan is only meaningful for a fixer-supported framework/platform
pair) and `runLoopCommand` + `loop` CLI dispatch in `src/cli.js`, writing `<out>/before` and
`<out>/after` reports plus a diff-report — same convention as before removal. Also caught and fixed
two passages that were already stale independent of this restoration: `src/cli.js`'s help text still
described the reverted 2-minute tunnel-gap refusal as current behavior, and `docs/cli-reference.md`'s
`rescan-local` comment still cited "a real gap between the two tunnels" as the reason to run it
separately from `scan-local`. Updated `AGENTS.md`, `README.md`, `SKILL.md`, and `docs/architecture.md`/
`docs/cli-reference.md` to present `loop` as the opt-in single-shot option next to the default
three-command path.

Verified: `npm run lint` clean; `node src/cli.js loop <fixture>` end-to-end with `afdocs` only
(scores and enhance diff matched the fixture's documented expected behavior, same as running the
three commands by hand); a second run with `--scanners is-agentic` opened two real Quick Tunnels
back-to-back in one process, both reachable on attempt 1/3 (44/100 → 71/100, is-agentic); full
`npm run verify-loop` (all three fixtures) green.

Also caught (via `git show ab703e1^:src/loop.js`, the pre-removal version) that the original
`runLoop` never had `runScanLocal`'s Jekyll guard — a latent bug predating removal, not something
this restoration introduced, but easy to fix while already in this function: added the same
`stack.framework === "jekyll"` check (Jekyll's build isn't an npm project, which
`ensureInstalled`/`buildSite` assume) to `runLoop`.

## 2026-09-12 — Documented the local-scan vs. deployed-URL score gap (no version bump)

Daniel's framing: local scanning (`scan-local`/`rescan-local`/`loop`) has a real pro (works with no
deployment, and — since it serves from domain-root — sidesteps #19's subfolder-URL scanner bug that
a real subfolder-deployed site like GitHub Pages project sites would hit) and a real con (some
fixer output needs actual deployment-platform behavior to verify, so local score can read lower than
a public scan of the same fixed site). Asked for this to be surfaced in docs, the agent skill, and
the tool's own output — not just known internally.

Traced the con to a specific, confirmed mechanism rather than a vague caveat: `lib/local-server.js`
only runs a platform's real edge runtime locally for Cloudflare Pages (`wrangler pages dev`) and
Vercel (`next start`) — every other platform (Netlify, GitLab Pages, any future generic fallback)
gets a plain `node:http` static-file server that serves file content only. Confirmed concretely for
Netlify: `applyNetlifyFixes` (`src/platforms/netlify.js`) writes a markdown-negotiation Edge
Function under `netlify/edge-functions/` that only Netlify's own deploy target executes — a local
scan against a Netlify-detected repo can never see that fix applied, so `content-negotiation`/
`markdown-negotiation-vary` reads as failing even right after `enhance` confirms it wrote the file.
Verified directly: built a Netlify-platform copy of the `astro-cf-pages` fixture and ran
`scan-local` against it — the new caveat fired, correctly.

Shipped: `local-server.js` now exports `PLATFORMS_WITH_EDGE_RUNTIME` (`["cloudflare-pages",
"vercel"]`, the single source of truth `startLocalServer`'s own dispatch already encoded). `loop.js`
adds `localScanCaveatFor(platform)`, returning a caveat message for anything outside that list;
`runScanLocal` and `runLoop` both emit it via `onProgress` and return it as `localScanCaveat`.
`cli.js`'s `scan-local`/`rescan-local`/`loop` commands print it (`console.warn`) and attach it as
`report.localScanNote`, which `report.js`'s `renderMarkdown` now renders as a blockquote note near
the top of `report.md` (and it round-trips into `report.json` for free, since it's just a field on
the report object) — never set by `scan`/`rescan` against a public URL. Documented the same
mechanism in `docs/architecture.md`, `ISSUES.md` (new entry), and `SKILL.md` (a paragraph on when
to relay this note to the user rather than reporting the local score as final).

Verified: `npm run lint` clean; a real `scan-local` run against a Netlify-detected fixture showed
the note in `onProgress` output, `report.md`, and `report.json`; the same run against Cloudflare
Pages/Vercel fixtures (via `npm run verify-loop`, all three fixtures) showed no note, confirming the
gate is platform-conditional and doesn't fire where it shouldn't.

## v1.16.0 — Markdown-negotiation middleware fix + `agent-headers` scanner

2026-10-17. A real production Astro + Starlight docs site on Cloudflare Pages, whose middleware
was derived from siteready's template, served clean markdown to scanners but not to real agent
sessions: Claude Code's WebFetch sends `Accept: text/markdown, text/html, */*` (UA `Claude-User`),
and with that header the site's nested `llms*.txt` indexes redirected to a section page,
`llms-full.txt` and every explicit `.md` sibling returned 404. The agents fell back to scraping
HTML. Every external scanner passed it.

**Template bug (Cloudflare Pages + Netlify).** Both treated every markdown-preferring or AI-bot
request as a page request: look up `<path>.md`, else serve `/404.md` with status 404. For a path
that already has an extension that lookup is `page.md.md`, `robots.txt.md`, `sitemap.xml.md`, so
GPTBot got a 404 for `robots.txt`/`sitemap.xml` and markdown-preferring clients got a 404 for the
`.md` URLs llms.txt advertises. Fixed: skip negotiation for any path ending in a file extension.
Also added `Claude-User` to `BOT_UA`. Vercel's Proxy was not affected (it falls through to normal
routing on a miss). This changes a shipped fixer's output, which AGENTS.md's "additive plugins"
rule otherwise forbids; it's a correctness fix to generated code, not a contract change, and
`enhance` still never overwrites an existing middleware, so already-enhanced sites must patch by
hand (release notes say how).

**Why the scanners missed it.** afdocs 0.20.0 checks each dimension with one header pattern:
`content-negotiation` sends `Accept: text/markdown` to pages (worked), `markdown-url-support`
fetches `.md` URLs with no Accept (worked), `llms-txt-links-markdown` assumes a `.md` link is fine
without fetching it, and for `.txt` links follows redirects and accepts any `text/markdown`
response, so a redirect to the section page counted as a pass.

**New scanner `agent-headers`** (`src/scanners/agent-headers.js`, default for scan/rescan and
scan-local/rescan-local/loop; in-house `fetch()`, no API cost). Collects URLs from `llms.txt`
(target path first, then origin root; follows linked `llms*.txt` one level), up to 5 per kind:
index files, `.md` links, pages, plus `robots.txt`/`sitemap.xml`. Requests each with a plain
request, Claude Code's headers, and a GPTBot UA, `redirect: "manual"`. Fails when a URL that works
for the plain request returns an error or redirects to a different path for an agent profile
(trailing-slash redirects are fine). Score = passing kinds / tested kinds.

Verified:
- `scripts/check-agent-headers.js` (added to `npm run lint`): runs the generated CF middleware
  against in-memory assets (all 4 checks pass) and a middleware with the old behavior (index files
  and `.md` links fail). Against the v1.15.0 template it fails 3 of 4 (index files, `.md` links,
  robots/sitemap).
- `verify-loop.js` now runs agent-headers too and asserts no failure after `enhance`.
- Live: three production sites score 100 (one now tests 5 index files, 5 `.md` links, 5 pages via
  its nested indexes). The docs site's pre-fix middleware, replayed under `wrangler pages dev`
  with its production URLs rewritten to localhost: score 50, index files and `.md` links fail.

## 2026-10-17 — afdocs pin 0.20.0 → 0.22.2 (no version bump)

Closes #1 (weekly `scanner-version-drift` issue). Ran both versions against the same production
docs site with siteready's exact flags (`check --format json --score --fixes --sampling
deterministic`): `results[]` keys and `scoring` keys (`checkScores` entries, `categoryScores`,
`resolutions`) are unchanged, so `normalize()` needs no change. 0.22.2 adds top-level
`requestSummary`/`networkContext` (ignored) and 5 checks (`bot-protection-interference`,
`embedded-data-serialization`, `markdown-link-portability`, `page-size-transfer`,
`single-fetch-completeness`); none removed or renamed, so `NOT_APPLICABLE_TO_CONTENT` ids still
match. Same site: 94/A on both. A diff of a 0.20-era baseline against a 0.22 rescan will list the
5 checks as new.

Verified: `npm run lint`, `check-scanner-versions` (both pins up to date), `verify-loop` all three
fixtures OK. Fixture baseline scores moved 0 → 41 under 0.22's new checks/weights (astro-cf-pages
and nextjs-vercel stay 41 → 41 after enhance, same as 0 → 0 under 0.20; those fixtures verify
specific checks, not the score).

## v1.16.1 — afdocs 0.22.2

2026-10-17. Release of the afdocs pin bump above (0.20.0 → 0.22.2, closes #1). No other change.

## 2026-10-17 — verify-loop: retry temp-dir cleanup on Windows EBUSY (no version bump)

CI for v1.16.1 failed on `windows-latest` only: all three fixtures verified, then
`rm(tmpDir)` threw `EBUSY: resource busy or locked, rmdir ...siteready-verify-loop-astro-cf-pages-...`
(the previous commit, same code, passed). The killed `wrangler pages dev` tree can hold a handle
briefly after exit. `scripts/verify-loop.js` now passes `maxRetries: 10, retryDelay: 500` to
`rm`, which Node retries on EBUSY/ENOTEMPTY/EPERM. Test-only change; the published 1.16.1 package
is unaffected.

## v1.17.0 — Starlight `.md` mirror: absolute links, components as markdown

2026-10-17. The same production Starlight docs site from v1.16.0 failed afdocs 0.22's
`markdown-link-portability` (path-relative links in `.md` siblings) and `markdown-content-parity`
(36–90% missing on card-based landing pages: `LinkCard` text lives in attributes, so raw JSX in the
`.md` carried none of it as text). Its mirror had the same shape as `MD_MIRROR_ENDPOINT`, which
served `entry.body` as-is, so every site enhanced by siteready inherited both failures.

- New generated `src/lib/md-mirror.js` (plain JS so a strict TS project doesn't flag it):
  `toAgentMarkdown(body, pageUrl, keepOrigin)` resolves markdown link/image targets and
  `href`/`src` attributes against the page's HTML URL (absolute with `site`, root-relative
  without), converts `LinkCard` (description on its own line: afdocs' substring match fails on
  `Title: Description`), `LinkButton`, `Badge`, `Aside`, `Card`, `TabItem`, drops `Icon`,
  `CardGrid`/`Steps`/`Tabs`/`FileTree` wrappers and import lines. Fenced code untouched.
- `MD_MIRROR_ENDPOINT` uses it; page URL honors `import.meta.env.BASE_URL`, home slug `index` → root;
  the llms.txt directive is absolute too.
- Existing `[...slug].md.ts`: never overwritten (unchanged rule), but the lib is still written and a
  warning names `toAgentMarkdown()` when the route serves `.body` without it.

Verified: `scripts/check-md-mirror.js` (added to lint) fails on the v1.16.1 fixer and passes now;
`verify-loop` all three fixtures OK (Starlight fixture 41 → 97 after enhance, 96 with the old
mirror); a copy of the Starlight fixture enhanced and built with real Astro: the warning fires
against the committed old route, and with it removed the new route builds, links come out absolute
against `site`, no relative links or component tags remain.

---

## v1.18.0 — Monorepo path detection + AWS (CloudFront + OpenNext) platform fixer

**Date:** 2026-10-17

**Why:** A production Next.js 16 pnpm monorepo on AWS (CDK + OpenNext) had no fixer path: the app
lives in `apps/web` (root `package.json` has no `next`), `detectStack` defaulted any Next.js repo
with no config file to Vercel, and `scan-local`/`loop` built and served from the repo root. Built
generically, not for that one repo; it stays a test target after this release, not a fixture.

**Changes**
- `detect-stack.js`: workspace discovery (npm/yarn `workspaces`, `pnpm-workspace.yaml`; `dir/*` and
  literal entries only). Given a workspace root it finds the single Astro/Next.js package (`siteRoot`);
  given an app dir it walks up (stopping at `.git`) to the workspace root (`workspaceRoot`) for platform
  signals. More than one framework package → unsupported, candidates listed. New platform id
  `aws-cloudfront-opennext` for Next.js, after `wrangler`/`vercel.json`/`netlify.toml`/GitLab and before the
  Vercel default. Signals: `open-next.config.*`, `sst.config.*`, or a `@opennextjs/aws`/`open-next`/
  `cdk-nextjs-standalone`/`cdk-nextjs`/`sst` dependency in the app, workspace root, any member, or an
  infra-looking sibling (has `cdk.json`/`sst.config.*`) that isn't a member. `detectStack` now always
  returns `siteRoot`.
- `platforms/aws-cloudfront-opennext.js`: writes `proxy.js` (Next ≥16) or `middleware.js` (older or
  unreadable version) for `Accept: text/markdown`; skips if any proxy/middleware (`.js/.mjs/.ts`, root
  or `src/`) exists. Always warns about the two things it can't check from a checkout: CloudFront cache
  key must include `Accept`, and `public/*.md` must resolve through CloudFront/S3. Does not edit infra.
- `loop.js`/`local-server.js`: install/build/start run from `siteRoot`; `ensureInstalled` checks the
  workspace root's `node_modules` and refuses to run `npm install` in a pnpm/yarn/bun workspace
  (tells the user to install first). The new platform runs `next start` and carries its own caveat.
- **Shipped-behavior change, `fixers/nextjs.js`:** the existing-file checks were too narrow for
  TypeScript/i18n apps. It now skips the generated `not-found.js` when any `not-found.{js,jsx,ts,tsx}`
  exists at any depth under `app/`, and skips `public/robots.txt` when `app/robots.{js,ts}` exists.
- Fixture `fixtures/nextjs-opennext-monorepo` (infra sibling, not a workspace member) + verify-loop
  entry; `node scripts/verify-loop.js <name>` runs one fixture. New `scripts/check-detect-stack.js`
  in `npm run lint` (temp layouts, no installs).

**Not verified / limits:** `next start` proves the negotiation code, not CloudFront cache-key
behavior or S3-served `public/` files; an OpenNext cache policy default for `Accept` could not be
confirmed from docs. `output: "standalone"` apps with `next start`: untested. The Next.js framework
fixer still writes no `llms.txt`/`.md` mirrors, so negotiation has nothing to serve on a site without
its own `.md` siblings. An existing proxy (common with i18n) is skipped, not merged.

---

## v1.19.0 — Next.js `llms.txt` + `.md` mirrors generated from the build output (#25)

**Date:** 2026-10-17

**Why:** On every Next.js platform the fixer only wrote `not-found`, `robots.txt` and the negotiation
file, so a site with no `.md` files gained almost nothing (dogfooding a production Next.js 16 pnpm
monorepo on AWS: afdocs 41 → 41). Next.js has no content convention to read from source, so the
generator works from the *build output* instead, which is the same for any content source.

**Changes**
- `src/templates/next-agent-readiness.mjs` (zero dependencies, copied verbatim into the site as
  `scripts/agent-readiness.mjs`): after `next build`, reads `.next/prerender-manifest.json` (page routes
  only, status 200, no `/_*` or file-extension routes), converts each prerendered HTML file to markdown
  (`<main>`, else body minus header/nav/footer; hidden/aria-hidden, scripts, styles, buttons, svg dropped;
  cards linked by their heading; tables, lists, code fences), writes `public/<route>.md` with the
  `llms.txt` directive first, and `public/llms.txt` (split into `/<section>/llms.txt` above ~30 KB,
  locale segments labelled by language name, noindex pages skipped, a description repeated site-wide
  omitted). Ownership is a trailing marker comment: it only replaces or removes files it wrote, skips
  `llms.txt` if an `app/llms.txt` route exists, and never fails the build (every error is a warning, exit 0).
  Page list comes only from the manifest: the runtime cache entries `next start` writes into
  `.next/server/app` (scanner probes) are not in it.
- Link origin: a page's canonical URL, else `og:url`, else `AGENT_READINESS_ORIGIN`; none means
  root-relative links plus a warning. (`og:image` is deliberately not used; it is often a CDN.)
- `fixers/nextjs.js`: copies the script and adds `"postbuild"` to `package.json` (indent and line endings
  preserved, listed under `written`) only if a `build` script exists and `postbuild` doesn't; otherwise
  skips and prints the line to add. Skips with a warning for `output: "export"` (public/ is copied before
  postbuild would run) and for the Pages Router. Always warns: add the generated files to `.gitignore`;
  a deploy that calls `next build` directly must run the script itself; server-rendered routes and the
  in-HTML `llms.txt` directive (afdocs `llms-txt-directive-html`, needs a layout change) aren't covered.
- Verified hook paths: `postbuild` runs under `npm run`, `pnpm run`, `pnpm -r` and `pnpm --filter`, and
  OpenNext's build (`pnpm build` / `npm run build`, as used by `cdk-nextjs-standalone`) runs the package's
  build script. A file written into `public/` after `next build` is served by `next start`, and takes
  precedence over a dynamic `[lang]` route.
- `scripts/check-next-agent-readiness.js` (in `npm run lint`): converter on React/RSC shapes, generator
  on a fake `.next` (ownership, stale removal, never-fail on missing/corrupt manifests, split,
  origin), fixer wiring (idempotent, preserves tabs, skips existing postbuild / export).
  `fixtures/nextjs-opennext-monorepo` now ships no `.md` and asserts `llms-txt-exists`,
  `markdown-url-support`, `content-negotiation` fail → pass (afdocs 41 → 59 locally); the
  `nextjs-vercel` fixture keeps its committed `.md` and asserts they stay byte-identical.
  `check-detect-stack.js` updated: the Next.js fixer now also writes the script.

**Dogfood (production Next.js 16 pnpm monorepo, local build, no deploy):** afdocs 41 → 89 (B), 92
markdown pages + `llms.txt`; `agent-headers` stays 100. Still failing: `content-negotiation` (an
existing `proxy.ts` is skipped, not merged), `llms-txt-directive-html` (layout change),
`cache-header-hygiene` (CDN config), `markdown-link-portability` warn (no canonical, so root-relative links).
50 of its 142 prerendered pages are empty redirect shells and were correctly skipped; no `/` page is
prerendered (the root is rewritten), so no `/index.md`.

**Limits:** converter is a small purpose-built one, not a full HTML parser (a player widget's status
text leaks into a page); `prerender-manifest.json` is a Next internal (version 4 today), and an
unrecognized format only warns. Versions: this is 1.19.0; 1.18.0 (monorepo + AWS) is unreleased.

---

## v1.19.1 — Local scans: non-hosted scanners bypass the tunnel; failed is-agentic scans are errors

**Date:** 2026-10-17

**Why:** Dogfooding `scan-local` with all three default scanners on a real Next.js site: `agent-headers`
scored 50 (then 25 after `enhance` added `.md` pages) against the tunnel URL but 100 against the same
server directly. The Quick Tunnel's Cloudflare edge 403s AI-crawler user agents (`ClaudeBot`, `GPTBot`;
confirmed with curl), which is what `agent-headers` sends, so it reported tunnel behavior as site failures.
Separately, `is-agentic` got a 502 problem body from the hosted service and the adapter normalized it as
a score-less result, printing `n/a/100 (F)` and `is-agentic: undefined -> undefined (NaN)` in the diff.

**Changes**
- `scan.js`: `HOSTED_SCANNERS` (moved from `loop.js`) and `targetFor(name, target, localTarget)`;
  `scanTarget` takes `localTarget`, used for every scanner except the hosted ones.
- `loop.js`: the tunnel target now returns `{ url: tunnel, localUrl: localhost }` and passes `localTarget`
  through `runLoop` and `runScanLocal`. Hosted scanners still get the tunnel; `afdocs` and `agent-headers`
  hit the local server.
- `scanners/is-agentic.js`: `assertCompleted` throws on a problem body or missing score, so the failure is
  recorded as a scanner error (partial report, skipped in the diff) instead of a result with no score.
- `scripts/check-scan-routing.js` in `npm run lint`.

**Verified:** `scan-local` on the same site with all three scanners: `agent-headers` 100 through the
tunnel run, `afdocs` 41, `is-agentic` reported as FAILED (partial scan). **Still open:** the `is-agentic`
502 itself (ISSUES.md).

---

## v1.19.2 — Generator: mirrors at canonical paths, `AGENT_READINESS_ORIGIN=none`, local builds use it

**Date:** 2026-10-17

**Why:** Improving a real Next.js/AWS site with v1.19.1 exposed three things. (1) Its default locale is
served unprefixed (`/academy`) through a rewrite of the prerendered `/en/academy`, so mirrors written at the
route path (`/en/academy.md`) were not where an agent lands by appending `.md` to the canonical URL, and
`/index.md` was never produced (no prerendered `/`). (2) Once pages declared a canonical, llms.txt linked
absolute production URLs, so a local scan followed the live site (`llms-txt-links-resolve` 0/50). (3) ESLint
flagged two unused bindings in the generated script.

**Changes**
- `next-agent-readiness.mjs`: a page's `.md` path is its canonical pathname when the canonical origin
  matches (first page wins on a collision); llms.txt grouping stays by route (language), URLs by canonical.
  `AGENT_READINESS_ORIGIN=none` forces root-relative links while keeping canonical paths. Removed an unused
  import and parameter.
- `lib/local-server.js`: `buildSite` runs the build with `AGENT_READINESS_ORIGIN=none`.
- Check script covers canonical-path mirrors and `none`.

**Dogfood:** with `--sampling none` and a production-mode build the site's local afdocs score is 95 (was 41);
the default sampling shows 59 because the sitemap and canonical URLs name the live host, so afdocs samples
only the start page. Not a site problem, but local scores are only final against a deployed URL.

---

## v1.19.3 — Never wire the mirror generator on OpenNext (v1.19.0-v1.19.2 broke a production site)

**Date:** 2026-10-17

**Incident:** `enhance` from v1.19.0-v1.19.2 wired the Next.js mirror generator on every Next.js platform,
including AWS CloudFront + OpenNext. Deployed to a real site, the generated `public/academy/`, `public/ko/`
and `public/playground/` directories became CloudFront behaviors (`<dir>/*`) routed to the S3 static bucket,
so every HTML page under those prefixes answered 403 on Staging and Production until the generator was
removed (confirmed from the distribution's behavior list). My smoke test requested only the new `.md` URLs.
The v1.19.0 WORKLOG entry's AWS warnings covered cache keys and `.md` reachability, not this.

**Changes**
- `enhance.js` passes `platform` to the framework fixer; `fixers/nextjs.js` does not wire the generator when
  `platform === "aws-cloudfront-opennext"` and warns why. The generator's header comment says the same.
- Fixtures: `nextjs-vercel` now ships no `.md` (generator produces them; asserts `llms-txt-exists`,
  `markdown-url-support`); `nextjs-opennext-monorepo` keeps committed `.md` and asserts the generator is NOT
  wired and `content-negotiation` flips. Check script covers the OpenNext skip.

**Limits:** OpenNext detection is signal-based (`open-next.config.*`, `sst`, `cdk-nextjs-standalone`, ...); a
site on OpenNext with none of them in the checkout is detected as Vercel and would still get the generator.
Anyone who ran `enhance` with v1.19.0-v1.19.2 on an OpenNext site should remove `scripts/agent-readiness.mjs`
and the `postbuild` hook, and check CloudFront behaviors for `public/` directories.


## 2026-10-25 — Google Analytics behind a consent banner, privacy page (no version bump)

Docs site only (`docs/`, GitHub Pages, Jekyll with `jekyll-theme-hacker`); no CLI change. Added Google Analytics 4
(`G-8EB1Z0RX3W`) in `docs/_includes/head-custom.html`: an inline script shows an Accept/Decline banner (styles injected by
the script, so a cached stylesheet can't leave it unstyled) and loads gtag only after Accept, only on `dkdev24.github.io`.
Choice in `localStorage` `siteready-consent` (own key: all Pages projects of this account share the origin). New
`docs/privacy.md` (`/privacy/`: GA, GitHub Pages logs, the storage key, the shared-domain note; the CLI is out of scope) and
`docs/_layouts/default.html`, a copy of the theme layout plus a footer privacy link (the theme has no footer hook).
Pattern from doverunner-lab's `Consent.tsx`; no internal identifiers. Not legally reviewed.

**Verified:** built locally with Jekyll 4.4 (default-layout config added for the test only, since GitHub Pages adds it via
plugins); real hostname served from the build with Playwright: banner shows, Accept loads the tag and persists, Decline
loads nothing, "Change cookie settings" clears the choice, localhost shows nothing. **Not verified:** the GitHub Pages build
itself (layout override + `relative_url` in an include), the live domain, GA Realtime. GitHub Pages cannot set a CSP header,
so none was needed.

## 2026-10-25 — GA and consent banner confirmed live (no version bump)

Follow-up to the entry above (past entries are never edited). The GitHub Pages build of `e2b4f28` succeeded: the layout
override and `relative_url` in `head-custom.html` work on Pages, and `/privacy/` returns 200. Daniel accepted on the live
site and GA Realtime showed the visit under `G-8EB1Z0RX3W`, so the consent-gated tag works end to end.

## v1.20.0 — Node 22 engines floor, Node 24 CI (not published to npm)

**Date:** 2026-10-26

- `package.json` `engines.node` `>=18` -> `>=22`: Node 20 and older are end of life and the Astro fixtures already need 22.12 or newer. Node 22 users stay supported. CI (`ci.yml`, `scanner-version-check.yml`) moved to Node 24, with `actions/checkout@v7`, `actions/setup-node@v7`, `actions/github-script@v9`. `npm run lint` and `npm run verify-loop` pass on Node 24.22.1; CI on `dff0343` is green on all OSes.
- Trigger: Node2Shell (CVE-2026-111497); plan in basecamp `NODE24-MIGRATION.md`. No source change, so no CLI behavior change.
- **Not published to npm** on Daniel's call: npm `latest` stays 1.19.3 (without the new engines floor) until `npm publish`. Tag `v1.20.0` and the GitHub release exist. Minor bump because the floor change is breaking for Node 18/20 users.


## v1.21.0 — SvelteKit + Cloudflare Pages fixer

**Date:** 2026-10-31

- Trigger: a scan of a public SvelteKit docs site (pele-animate, adapter-static on Cloudflare Pages, monorepo) scored 59/100 on is-agentic and 85/100 on afdocs, and `enhance` refused it (`framework=unknown`). Design rule from Daniel: fix as much as possible without major structural changes to the target; anything needing a content decision stays a warning for a human or coding agent.
- New `src/fixers/sveltekit.js` + `src/templates/sveltekit-agent-readiness.mjs`. The template is wired as `postbuild` and post-processes the build output dir (`build/`, or adapter-static's `pages` option), so `src/` is never touched: missing `<link rel="canonical">` (from og:url), homepage JSON-LD (`WebSite`, override with `AGENT_READINESS_SCHEMA_TYPE`), a visually hidden llms.txt pointer in every page, `.md` mirrors incl. `/index.md` and `/404.md`, and `llms.txt`, each only when absent. Site-owned `.md`/`llms.txt` are never overwritten; path-relative links in them are reported as a warning.
- `detect-stack.js`: `@sveltejs/kit` -> `sveltekit`; new `platformRoot` (dir holding wrangler config). `enhance.js` writes the Cloudflare Pages `functions/_middleware.js` at `platformRoot` for SvelteKit only, because Pages resolves `functions/` from the project root, which in a monorepo sits above the app dir. Supported: sveltekit + cloudflare-pages.
- The parser/converter is duplicated from `next-agent-readiness.mjs` (each template is copied standalone into the target). Extract a shared core when a third framework needs it.
- **Verified (local, on a copy of the site):** `enhance` wrote 3 files and edited 1 line of `site/package.json`; `pnpm build` ran the postbuild; with the origin rewritten to localhost so afdocs stays on the local build, afdocs went 85 (B) -> 95 (A) via `wrangler pages dev` (content-negotiation FAIL -> pass, llms-txt-directive-html and markdown-url-support WARN -> pass). curl confirmed `Accept: text/markdown` on `/` returns markdown with `Vary: Accept` and a markdown 404. `scripts/check-sveltekit-agent-readiness.js` added to lint.
- **Not verified:** is-agentic's score (hosted scanner, needs a deployed URL) and the effect of the hidden pointer on it; Netlify/adapter-cloudflare SvelteKit; SSR routes (not covered). Not published, tagged or committed.


## 2026-10-31 — Stale version/Node wording fixes (no version bump)

**Date:** 2026-10-31

- Fixed stale user-facing wording left behind by the v1.21.0 release: `README.md` status header `v1.10` -> `v1.21.0` (table rows verified still accurate — scanners incl. agent-headers default + Ora opt-in, fixers incl. SvelteKit adapter-static on Cloudflare Pages); `docs/install.md` and `docs/index.md` "Needs Node ≥18" -> "Needs Node ≥22" (matches `package.json` `engines`); `AGENTS.md` Node version note "siteready itself needs Node ≥18" -> "≥22".
- `HANDOFF.md` Current Version updated: `1.21.0` is committed, tagged `v1.21.0`, and published to npm (npm `latest` = 1.21.0, verified) — supersedes the "uncommitted / not on npm" note. Past WORKLOG entries left untouched per the append-only rule.
- `npm run lint` passes (all 8 checks). Docs-only change; no `verify-loop` run (no core-logic change). Committed locally, not pushed.

## 2026-10-31 — Duplicate {% seo %} tag on docs site (no version bump)

- Live bug: every page at dkdev24.github.io/siteready/ emitted 2× `<title>`, 2× meta description, 2× canonical, 2× og:url, 2× twitter:card and 2× WebSite JSON-LD — `{% seo %}` was rendered both by `docs/_layouts/default.html:11` and by `docs/_includes/head-custom.html:1` (the latter added accidentally in the GA-consent work, e2b4f28).
- Fix: deleted the `{% seo %}` line from `head-custom.html`; the layout's own tag is the canonical placement (jekyll-theme-hacker origin). Only one layout exists and it is the include's only consumer, so each page now emits exactly one set.
- `npm run lint` passes (all 8 checks). Docs-only change; no `verify-loop` run (no core-logic change). Committed locally as `d6f6bc4`, not pushed.

## 2026-10-31 — Docs site AEO pass (no version bump)

- New `docs/faq.md`: 8 Q&As derived from existing copy (score meaning, scanners-vs-direct, GEO skill packs, MIT/commercial, supported frameworks, Node ≥22, no-deploy guarantee, privacy). Linked from `docs/index.md` Docs list.
- `docs/_includes/head-custom.html`: added `FAQPage` JSON-LD conditional on `/faq.html` (8 questions mirroring the FAQ page) and `SoftwareApplication` JSON-LD on `/` only (name, DeveloperApplication, Node 22+, npm download URL, MIT, price 0). JSON validated; Liquid if/endif balanced.
- `docs/llms.txt`: replaced the 2-line stub with a real index — "when to use this" section (the Jekyll fixer warns to add this by hand) plus a page list with one-liners and source links (absolute URLs).
- `docs/why.md`: compact comparison table near the top (siteready / GEO skill packs / direct scanner use × scores reproducible / fixes are code / verify-before-deploy), prose untouched.
- `docs/robots.txt`: appended `Sitemap:` line. `docs/404.md`: Home link now uses `{{ '/' | relative_url }}` (was hardcoded `/`, rendering as the dkdev24.github.io root).
- `npm run lint` passes (all 8 checks). Docs-only change; no `verify-loop` run (no core-logic change). Committed locally, not pushed. Open: og:image still missing (needs image design).

## 2026-11-01 — Dependabot fixture bumps #3/#4 merged (no version bump)

- Merged via `gh pr merge --squash` (repo forbids merge commits): #3 undici 8.10.2 → 8.12.3 and #4 postcss-selector-parser 6.1.4 → 6.1.5, both lockfile-only in `fixtures/astro-starlight-cf-pages/package-lock.json`. PR #2 (next 16.3.4 → 16.4.1, fixtures/nextjs-vercel) left open.
- `npm run lint` passes (8/8). `npm run verify-loop` passes on all 4 fixtures (astro-starlight-cf-pages afdocs 41 → 97; astro-cf-pages, nextjs-vercel, nextjs-opennext-monorepo all verified). First loop run hit a 30s `wrangler pages dev` cold-start timeout (workerd download) and a later run hit ENOSPC on /tmp (512M tmpfs) — both environmental; re-ran with warm cache and TMPDIR on the home disk, full pass, exit 0.
- No npm publish: package is at 1.21.0 = npm `latest`, and the merged changes are fixture-lockfile-only (`fixtures/` is not in the published `files`), so a bump would ship a byte-identical tarball. Skipped deliberately, reported to Daniel.

## 2026-11-01 — Dependabot #2 merged (no version bump)

- Merged via `gh pr merge --squash` (repo forbids merge commits): #2 next 16.3.4 → 16.4.1 in `fixtures/nextjs-vercel` (package.json + package-lock.json). No open dependabot PRs left.
- `npm run lint` passes (8/8). `npm run verify-loop` passes on all 4 fixtures including nextjs-vercel on Next 16.4.1 (exit 0; TMPDIR on home disk to avoid the 512M /tmp tmpfs).
- No npm publish: fixture-only change, same rationale as #3/#4 (1.21.0 = npm `latest`).

## 2026-11-02 — dependabot #5/#6/#7/#8 merged (no version bump)

- Per Daniel's "test then merge": merged all 4 PRs into a temp branch first, ran `npm run lint` (8/8 pass) and `npm run verify-loop` (all 4 fixtures pass — astro-starlight afdocs 41→97 on astro 7.4.4 + vite 8.3.5, nextjs-vercel OK; TMPDIR on home disk, /tmp tmpfs is only 512M), then squash-merged each PR and deleted the temp branch.
- #5 source-map-js 1.2.1→1.2.2 (`fixtures/nextjs-vercel` lockfile); #6 zod 4.5.4→4.6.7, #7 vite 8.2.2→8.3.5, #8 astro 7.3.1→7.4.4 (package.json + lockfile) — all in `fixtures/astro-starlight-cf-pages`, none shipped.
- PR #7's Windows CI failed once: `wrangler pages dev` local server not ready within 30s (cold-start workerd download — same environmental flake as the 2026-11-01 local runs; the Astro build itself succeeded). Reran the Windows job → passed, so not a vite regression. All 4 PRs green on macOS/Windows/Ubuntu before merge.
- No npm publish: fixture-only changes, 1.21.0 = npm `latest` (same deliberate skip as #2/#3/#4). No open dependabot PRs left.
- Note: `gh pr merge --squash` pushes straight to origin/main; local `git pull --ff-only` after.

## 2026-11-03 — Dependabot #9/#10 merged (no version bump)

- Per Daniel's "test then merge": squash-merged #9 sharp 0.35.4→0.35.5 (`fixtures/astro-starlight-cf-pages`, package.json + lockfile) and #10 zod 4.5.4→4.6.7 (`fixtures/astro-cf-pages`, lockfile-only).
- `npm run lint` passes (8/8). `npm run verify-loop` passes on both touched fixtures. GitHub CI green on macos/ubuntu/windows for both PRs before merge.
- No npm publish: fixture-only changes, 1.21.0 = npm `latest` (identical tarball). Issue #11 (Scanner CLI drift) deliberately left open — deliberate pin-bump, not auto-merge. No open dependabot PRs left.

## 2026-11-04 — Dependabot #12 merged (no version bump)

- Per Daniel's "test then merge": squash-merged #12 astro 7.3.1→7.3.3 (`fixtures/astro-cf-pages`, package.json + lockfile) after testing on a temp branch first.
- `npm run lint` passes (8/8). `npm run verify-loop` exit 0 — astro-cf-pages verified OK; nextjs-vercel's Next.js 16.4.1 Turbopack prerender error (`Cannot read properties of null (reading 'useContext')`) is the known pre-existing environmental flake, unrelated to this PR (same fixture untouched by it).
- GitHub CI green on macos/ubuntu/windows for the PR before merge.
- No npm publish: fixture-only change, 1.21.0 = npm `latest` (identical tarball). No open dependabot PRs left on siteready. doverunner-lab #19 (company repo) reported only, not touched.

## 2026-11-05 — Dependabot #13 merged (no version bump)

- Per Daniel's "test then merge": squash-merged #13 vite 8.2.2→8.3.5 (`fixtures/astro-cf-pages`, lockfile-only) after testing on temp branch `tmp-pr13-test` (deleted after merge).
- `npm run lint` passes (8/8). `npm run verify-loop`: astro-cf-pages verified OK (afdocs baseline 41/100 → http-status-codes + content-negotiation fail→pass, agent-headers 100/100). Same vite 8.3.5 already verified via PR #7 on astro-starlight-cf-pages, so no new risk.
- GitHub CI green on macos/ubuntu/windows for the PR before merge.
- No npm publish: fixture-only change, 1.21.0 = npm `latest` (identical tarball). No open dependabot PRs left on siteready.
- New finding (documented for future reference): the recurring nextjs-vercel verify-loop failure root cause is now identified — `scripts/verify-loop.js`'s `fs.cp` copies `.bin` symlinks as absolute paths, so the tmp fixture tree loads `next` from the source tree together with `react` from the tmp tree → duplicate React → `useContext` null prerender crash. Only manifests when the fixture's node_modules is already installed; unrelated to any dependabot PR.

## 2026-11-05 — verify-loop symlink fix verified (no version bump)

- This morning's `scripts/verify-loop.js` one-liner (`fs.cp(..., { recursive: true, verbatimSymlinks: true })`) is now verified: full `npm run verify-loop` green on all fixtures, including nextjs-vercel (previously crashed with duplicate-React `useContext` null during prerender) and nextjs-opennext-monorepo.
- Root cause (unchanged): `fs.cp`'s default symlink handling rewrites `.bin` relative symlinks as absolute paths into the source tree, so the tmp fixture copy loads `next` from the source tree while `react` resolves from the tmp copy.
- Change is working-tree only (uncommitted) — ready for Daniel's commit approval.

## 2026-11-06 — Dependabot #14/#15 merged (no version bump)

- Per Daniel's "test then merge": squash-merged #14 sharp 0.35.4→0.35.5 and #15 devalue 5.9.2→5.9.4, both lockfile-only in `fixtures/astro-cf-pages`, after testing on temp branch `tmp-dependabot-14-15` (deleted after merge).
- `npm run lint` passes (8/8). `npm run verify-loop`: astro-cf-pages verified OK (afdocs baseline 41/100 → http-status-codes + content-negotiation fail→pass, agent-headers 100/100 — same signature as the #13 verification).
- GitHub CI green on macos/ubuntu/windows for both PRs before merge.
- No npm publish: fixture-only changes, 1.21.0 = npm `latest` (identical tarball). No open dependabot PRs left on siteready.

## v1.22.0 — .md-sibling duplicate check + fixer (#30)

**Date:** 2026-11-10

- Trigger: a Search Console "duplicate without user-selected canonical" alert on the personal blog, and the same pattern found by hand on three more sites (a production Astro + Starlight docs site, 540 .md; a story site, 784 .md; a SvelteKit docs site, 40 .md) — all fixed manually the same day with `/*.md` + `X-Robots-Tag: noindex`. Daniel: make it a siteready feature instead of a one-off fix. Decisions approved 2026-11-10 (all as recommended): check lives in the `agent-headers` scanner, Jekyll/GitHub Pages report-only, `enhance` auto-fixes, check id `md-duplicate-signal`.
- New check `md-duplicate-signal` in `src/scanners/agent-headers.js`: reuses the `.md` link probe set; fails a `.md` URL only when (a) the `.md` responds 200, (b) its HTML twin (same path minus `.md`, trailing-slash and `/index` variants tried) responds 200, (c) the `.md` response has no `Link: rel="canonical"` and no `X-Robots-Tag: noindex`. No twin → pass. `robots.txt` Disallow does not count. Own `fix` text (the generic middleware text would be wrong here).
- Found while implementing: the scanner never collected `.md` links from a Starlight-generated llms.txt — `extractLinks` only matched absolute URLs and `](...)` targets, but the Starlight fixer writes bare root-relative paths (`markdown: /slug.md`). Extended `extractLinks` with a third alternative for bare root-relative `.md` paths (lookbehind keeps it from matching the path part of an absolute URL to another host). Without this the new check skips on exactly the sites it exists for; the pre-existing verify-loop never caught it because no fixture asserted on `agent-headers-md-links`.
- Fixers (platform axis, `src/platforms/` + new shared `src/lib/headers-file.js`): Cloudflare Pages and Netlify write/merge `/*.md` + `X-Robots-Tag: noindex` into the publish dir's `_headers` (`public/`, SvelteKit `static/`; creates the file, appends the block, or adds just the header line to an existing block — never rewrites other rules, preserves EOL/indent). Vercel merges a `/:path*.md` noindex rule into `vercel.json` (creates it when absent; unparseable file becomes a warning, never clobbered). CloudFront/OpenNext is warning-only (siteready never edits infra code) with the exact response-headers-policy instruction. GitHub/GitLab Pages untouched — report-only by decision. `enhance.js` now passes `{ framework, siteRoot, platformRoot }` to platform fixers (extra arg ignored by the ones not touched).
- New fixture `fixtures/astro-md-duplicates-cf-pages/` (minimal Astro + CF Pages, static `.md` siblings, hand-written llms.txt in the Starlight generator's bare-path format) + verify-loop case proving `md-duplicate-signal` flips fail → pass and enhance writes `public/_headers`. Proved empirically that `wrangler pages dev` applies `_headers` through the middleware's `next()` passthrough.
- Local-verification gap, handled honestly: `next start` never applies `vercel.json`, the generic static server ignores `_headers`, and CloudFront is warning-only — so for those platforms the rescan can't flip the check. The verify-loop runner now exempts `md-duplicate-signal` failures unless the platform is `cloudflare-pages`; the nextjs-vercel case instead asserts the `vercel.json` rule was written, and the nextjs-opennext case asserts the CloudFront noindex warning. `scripts/check-agent-headers.js` updated: the in-memory assets model a site with the `_headers` fix (`.md` responses carry noindex), a no-signal scenario proves the check fails on the twinned page but not on a twin-less orphan `.md`, and `scripts/check-middleware-dedup.js` now asserts on the middleware write specifically (the fixer also writes `_headers`).
- **Verified:** `npm run lint` green (8/8 checks). Full `npm run verify-loop` green on all 5 fixtures (note: `/tmp` is a 512M tmpfs and the OpenNext fixture copy needs 461M — the loop failed with ENOSPC there; reran with `TMPDIR` on the home disk). Live scans of the three manually fixed sites: the docs site and the SvelteKit docs site pass `md-duplicate-signal` (5/5 `.md` links each carry the signal); the story site's llms.txt advertises no `.md` links so the check skips — 10/10 sampled story `.md` URLs return 200 + `X-Robots-Tag: noindex` by direct curl, so the condition holds there too. All three repos left clean (read-only scans).
- **Not done:** not pushed, not published to npm, no tag — needs Daniel's approval per repo rules. GitHub CI not run (no push yet).

---

## 2026-11-11 — afdocs pin 0.22.2 → 0.23.0, closes #11 (no version bump)

- `PINNED_VERSION` in `src/scanners/afdocs.js` bumped to 0.23.0; pin mentions in AGENTS.md and
  docs/architecture.md updated.
- Verified before bumping: `AFDOCS_VERSION=0.23.0 npm run verify-loop` green on all fixtures;
  `npm run lint` passes; live scan of a docs site gives a byte-identical report (apart from timestamp)
  under 0.22.2 and 0.23.0, so `normalize()` needs no change.
- `check-scanner-versions` now reports all pins up to date.

---

## 2026-11-11 — v1.22.0 shipped (GitHub release + npm) (no version bump)

- Pushed `main` (afdocs pin bump, #11 auto-closed). v1.22.0 tag already existed at `5433dce` (before the pin bump).
- Published `siteready@1.22.0` to npm from a `git archive v1.22.0` extract in a temp dir, not from `main`, so the tarball matches the tag (afdocs pin 0.22.2). Created GitHub release `v1.22.0` with generic notes (public repo: no site names).
- Not released: the afdocs 0.23.0 pin sits on `main` only. Daniel asked not to cut a version yet; next release (likely 1.22.1) picks it up.

## 2026-11-11 — undici 8.10.2 → 8.12.4 in astro-cf-pages fixture, fixes 8 Dependabot alerts (no version bump)

- 8 open Dependabot alerts (#65, #64, #63 high; #62, #61 medium; #23 high; #22, #21 medium), all undici, transitive via `unifont -> ^8.0.0`, resolved 8.10.2 in `fixtures/astro-cf-pages/package-lock.json`. Vulnerable range >= 8.0.0 < 8.12.2; first patched 8.12.2.
- `npm update undici` in the fixture: undici 8.10.2 → 8.12.4, still transitive via unifont (no override/direct dep needed — `^8.0.0` range allows it). Only undici's version/resolved/integrity changed; the 81 deleted lines are `libc`/`glibc`/`musl` optional-dep platform arrays npm 10 prunes when rewriting the lockfile (regenerated from package metadata, not needed by `npm ci`).
- Other fixture lockfiles already patched: astro-starlight-cf-pages 8.12.3, astro-md-duplicates-cf-pages 8.12.4. No other fixture pins undici < 8.12.2.
- No open Dependabot PRs existed for this — bumped by hand.
- Verified: `npm run lint` 8/8; full `npm run verify-loop` green on all 5 fixtures (TMPDIR on home disk — /tmp is a 512M tmpfs and the OpenNext fixture copy needs 461M).
- No npm publish — fixture-only change, 1.22.0 = npm `latest`, same tarball. Pushed to `main`.

---

## v1.22.1 — afdocs 0.23.0 pin + fixture undici bump

**Date:** 2026-11-11

- afdocs pin 0.22.2 → 0.23.0 (closes #11; verify-loop green, live scan identical, no `normalize()` change).
- `fixtures/astro-cf-pages` lockfile: undici 8.10.2 → 8.12.4 (fixes 8 Dependabot alerts; fixture-only, not in the npm tarball).
- `npm run lint` passes. Published from `main` at the version-bump commit; tag `v1.22.1` + GitHub release.

## v1.22.2 — Code scanning fixes (backslash escape in agent-readiness templates)

**Date:** 2026-11-12

- Closed 3 `js/incomplete-sanitization` alerts (agent-readiness template pipe escape, in `next` and `sveltekit` templates plus the `nextjs-vercel` fixture copy): `.replace(/\|/g, "\\|")` became `.replace(/[\\|]/g, "\\$&")` so backslashes are escaped with the delimiter. Added workflow-level `permissions: contents: read` to `ci.yml` (`actions/missing-workflow-permissions`). `npm run lint` (incl. template checks) passes. Commit `1696201`. Published from `main` at the version-bump commit; tag `v1.22.2` + GitHub release. The templates under `src/templates/` ship in the npm tarball, so users generating the script now get the escaped version.

## 2026-11-15 — Dependabot #16/#17 merged (no version bump)

- Per Daniel's "test then merge": squash-merged #16 astro 7.3.3→7.4.7 in `fixtures/astro-cf-pages` (`04b8a1d`) and #17 astro 7.4.4→7.4.12 in `fixtures/astro-starlight-cf-pages` (`23baeba`), both package.json + lockfile, after testing on temp branch `temp-pr16-17-test` (deleted after merge).
- `npm run lint` passes (8/8). Full `npm run verify-loop` green on all 5 fixtures (TMPDIR on home disk). First verify-loop run failed on the known wrangler cold-start flake (local server not ready within 30s — workerd first-run download); warmed up with `npx -y wrangler pages dev` once and re-ran green.
- Dependabot astro alerts #72/#74 (astro-cf-pages) show `fixed` after the merge; #73/#75 (astro-starlight-cf-pages) still `open` pending Dependabot rescan — lockfiles already at astro 7.4.12, above the 7.4.7 patch floor. Remaining 7.3.3/7.4.4 strings in the lockfiles are p-limit/uploadthing, not astro.
- No npm publish: fixture-only changes, 1.22.2 = npm `latest` (identical tarball). No open dependabot PRs left on siteready.

## 2026-11-18 — Dependabot #18/#19 merged (no version bump)

- Per Daniel's "test then merge": squash-merged #18 next 16.4.1→16.4.5 in `fixtures/nextjs-vercel` (`49f3953`) and #19 next 16.4.2→16.4.5 in `fixtures/nextjs-opennext-monorepo` (`959f42d`), both package.json + lockfile, after testing on temp branch `temp-pr18-19-test` (deleted after merge).
- `npm run lint` passes (8/8). Full `npm run verify-loop` green on all 5 fixtures (TMPDIR on home disk; wrangler pre-warmed, no cold-start flake this time). Catch: the first verify-loop run built Next.js 16.4.2, not 16.4.5 — verify-loop copies fixture trees including pre-installed node_modules and never runs install, so the bumped lockfile wasn't exercised. Ran `npm ci` in both fixtures (next 16.4.5 confirmed in node_modules, no lockfile changes) and re-ran verify-loop green with 16.4.5 actually built. Lesson for future dep-bump tests: `npm ci` the touched fixtures before verify-loop, or the test silently validates the old version.
- Dependabot next alerts #76/#77/#78 all show `fixed` after the merge (fast rescan).
- New open alerts #79/#80/#81 (picomatch, high, ReDoS via single-branch repeated extglobs) appeared during this session — no patched version exists yet, so not actionable; left for Daniel's call.
- No npm publish: fixture-only changes, 1.22.2 = npm `latest` (identical tarball). No open dependabot PRs left on siteready.

## 2026-12-01 — afdocs pin 0.23.0 → 0.24.0, closes #20 (no version bump)

- `PINNED_VERSION` in `src/scanners/afdocs.js` bumped to 0.24.0; pin mentions in AGENTS.md and
  docs/architecture.md updated.
- Verified before bumping: manual scan comparison of example.com under 0.23.0 and 0.24.0 — both
  39/100, 28 checks, normalized reports identical apart from timestamps, schema compatible, so
  `normalize()` needs no change. After the pin change: `npm run lint` 8/8; `npm run verify-loop`
  green on all 5 fixtures (TMPDIR on home disk; wrangler pre-warmed, no cold-start flake).
- `check-scanner-versions` now reports all pins up to date.

## v1.22.3 — afdocs 0.24.0 pin

**Date:** 2026-12-01

- afdocs pin 0.23.0 → 0.24.0 (closes #20; verify-loop green, manual scan identical, no
  `normalize()` change).
- `npm run lint` passes. Version-bump commit on `main`; tag `v1.22.3`, GitHub release and npm
  publish follow at publish time (Daniel publishes from his Mac).

## 2026-12-06 — 1.22.3 publish bookkeeping (no version bump)

- npm publish done by Daniel from his Mac on 2026-12-05 (npm `latest` = 1.22.3, verified
  2026-12-06 via `npm view siteready version`).
- Tag `v1.22.3` created on the version-bump commit `8885c45` and pushed; GitHub release
  "v1.22.3 — afdocs 0.24.0 pin" created (notes from the v1.22.3 entry above).
- HANDOFF "publish pending" notes updated to published (Current Version, Right Now).

## 2026-12-25 — domutils fixture override (no version bump)

- Per Daniel's approval, added `domutils: ^4.1.0` overrides to the three Astro
  fixtures (astro-cf-pages, astro-md-duplicates-cf-pages,
  astro-starlight-cf-pages); lockfiles resolve domutils 4.1.2 (`b814efb`).
- Verified in a throwaway clone first (root lint + astro-cf-pages fixture
  build), then `npm run lint` 8/8 on the real tree. Fixture-only, no npm publish.
- Dependabot alerts #93/#94/#95 all show `fixed` after push. A new alert #96
  (postcss-selector-parser, medium, astro-starlight fixture) appeared on
  rescan; patched same day per Daniel's approval (`d26397c`, lockfile-only
  6.1.5→6.1.6, lint 8/8), alert #96 fixed, open alerts 0, Dependabot PR #23
  closed as superseded.
