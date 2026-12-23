# AGENTS.md

Instructions for AI agents (Claude Code, OpenCode, and others) working in this repo.

## System Documents

Only `HANDOFF.md` is read at session start. Open the others when the task needs their detail.

| Document | Holds | Update |
|---|---|---|
| `HANDOFF.md` | Dashboard: version, top blocker, pointers to the docs below | End of every session. **Under 80 lines**; overflow goes to a doc below, with a pointer left here |
| `NEXT_ACTIONS.md` | Open TODOs, numbered, oldest unresolved first | When a session closes, adds or reprioritizes an item. Replace the contents, don't append |
| `ISSUES.md` | Known limitations not yet actioned | Append as needed. Remove an entry only when actually resolved (not worked around), and record the fix in `WORKLOG.md` |
| `WORKLOG.md` | History: what happened, why, how it was verified | Append at the end of every session that changes code or makes a significant decision: `## vX.X.X — Title`, or `## <date> — Title (no version bump)`. Never edit past entries |

Version `x.x.x`: patch = small changes, minor = new subsystems, major = engine-complete milestones.

## Project Notes

- `siteready` is a CLI tool: scan a site with multiple agent-readiness scanners, normalize
  results into one scorecard, auto-fix supported issues, re-scan, and diff. See README.md
  for usage and CONTRIBUTING.md for how to add new scanners/fixers.
- Run `node scripts/check-syntax.js` (aliased as `npm run lint`) and `node scripts/verify-loop.js`
  (`npm run verify-loop`) before committing changes to core logic.

### Key Paths

| Path | Purpose |
|---|---|
| `src/cli.js` | CLI entrypoint (scan / enhance / rescan / diff-report / scan-local / rescan-local) |
| `src/scan.js`, `src/scanners/` | Scanner orchestration (afdocs, is-agentic, ora, agent-headers) |
| `src/enhance.js`, `src/fixers/` | Framework/platform detection + auto-fixers |
| `src/skill-install.js`, `src/installers/` | `install-skill` command — writes SKILL.md into an agent's skill-discovery path |
| `src/report.js`, `src/diff-report.js` | Scorecard normalization + before/after diffing |
| `src/loop.js` | Local scan orchestration (`scan-local`/`rescan-local`, plus the single-shot `loop` command), no live deployment |
| `fixtures/astro-starlight-cf-pages/`, `fixtures/astro-cf-pages/`, `fixtures/nextjs-vercel/`, `fixtures/nextjs-opennext-monorepo/` | Reference fixer targets + reproduction steps |
| `scripts/verify-loop.js` | CI verification of the scan-local→enhance→rescan-local cycle |
| `siteready-plan.md` | Original design plan — **frozen, not maintained.** Historical design rationale only; its §13 lists where it's now wrong. Don't update it; don't cite it as current state |
| `SKILL.md` | Claude Code skill entrypoint — orchestration instructions for running siteready as an agent, cwd-agnostic (uses `<skill-dir>`) |

## Standing Development Rules

- **siteready is a tool, not a skill — and `SKILL.md` never implements behavior.** Humans run the
  `siteready` binary, agents read `SKILL.md`; both drive one engine. `SKILL.md` says *when* to run
  which command and how to read the output, and must never contain logic, heuristics or a workaround
  that isn't in `src/`. New capability lands in `src/` as a CLI command or flag. If a change would
  only work when an agent is driving, it's in the wrong place.
- **This is a public repo — don't write employer-internal identifiers into it.** No internal
  hostnames, document/wiki names, objective/KPI references, or links into private repos. Describe a
  dogfooded site generically ("a real production Astro + Starlight docs subdomain, no public API").
  Existing occurrences in git history and past `WORKLOG.md` entries were **deliberately accepted**
  (NEXT_ACTIONS.md #11): don't re-litigate or purge them.
- **Scanners and fixers are additive plugins.** A new scanner adapter (`src/scanners/`) or framework
  fixer (`src/fixers/` + `src/platforms/`) means new files only — never modify the contract or
  behavior of ones already shipped. See `CONTRIBUTING.md`.
- **Every scanner adapter must invoke its CLI through `src/lib/npx-runner.js`**, never its own
  `child_process` call.
- **A scanner CLI exiting non-zero is expected, not a tool failure**: the scanned site failed checks.
  Only a missing/unparseable stdout is a real invocation failure.
- **Scanner CLIs are pinned to exact versions** in each adapter file, never a bare `npx`. Bump
  deliberately and re-verify that adapter's `normalize()` against the new output. Drift checks and
  env overrides: `docs/architecture.md`.
- **`enhance` never commits or pushes on its own.** It writes to the working tree and either opens
  a PR (`--pr`, needs a git remote + authenticated `gh`) or leaves an unstaged diff for review. It
  also never overwrites a file the target repo already has — it skips and reports instead.
- **New scanner integrations prefer CLI/API/MCP over UI scraping.** A scanner with no CLI/API stays
  manual/optional rather than being automated via headless browser (see `docs/architecture.md`).
- **Cross-platform is a real correctness bar** (Windows/macOS/Linux, tested in CI): `.cmd` shims on
  Windows need `spawn(..., { shell: true })`; killing a process tree there needs `taskkill /t`.
- **"Node.js vX is not supported" from `scan-local`/`verify-loop.js`** is a fixture's dependency, not
  siteready (Node ≥22): upgrade Node, don't downgrade a fixture's declared range.
