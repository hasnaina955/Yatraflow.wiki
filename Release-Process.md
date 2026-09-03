# Release Process

How code becomes a release, and how releases reach production.

---

## Branch flow

```
redesign/calm-travel-intelligence   →  test  →  main
        (milestone releases)         (PR)    (user-gated)
```

1. **`redesign/**` work branches** — all changes land here first, as milestone releases. Nothing pushes without local verification and the user's explicit confirmation.
2. **`test`** — when a redesign cycle completes, it progresses via **pull request** (never a direct push). This is the branch Vercel previews historically built from.
3. **`main`** — production (auto-deploys to Vercel). Merges are explicitly user-gated.

## Milestone → release

Each roadmap milestone (see [ROADMAP.md](https://github.com/hasnaina955/Yatraflow/blob/main/ROADMAP.md)) ships as a versioned release on the work branch:

- Version bump in `package.json` + lockfile
- [CHANGELOG.md](https://github.com/hasnaina955/Yatraflow/blob/main/CHANGELOG.md) entry (Keep-a-Changelog; lead sentence = the user-visible outcome)
- README update when feature-worthy
- The roadmap's **progress ledger** ticks in the same commit

## The verify gate

Before any push: **`npm run verify`** = `tsc -b --clean` → fresh typecheck → full test suite → production build. Bare commands only — no `cmd /c "%ERRORLEVEL%"` wrappers (they mask real exit codes; this caused local-passes/Vercel-fails drift twice). CSS breakage is invisible to tsc and tests — only the full vite build sees it; treat any minify warning as a latent blocker.

## CI

`.github/workflows/ci.yml` runs the same `npm run verify` on every PR to and push of `main` — a deploy-breaking change can't reach Vercel unnoticed.

---

**Related:** [[Design Decisions]] · [AGENTS.md](https://github.com/hasnaina955/Yatraflow/blob/main/AGENTS.md) (full workflow rules)

*Canonical doc: [AGENTS.md §2–3](https://github.com/hasnaina955/Yatraflow/blob/main/AGENTS.md)*
