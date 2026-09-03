# YatraFlow Wiki

**YatraFlow** is a collaborative trip-planning app for India — build the route, see every time and cost impact, and keep your whole crew on the same page. No bookings, no payments: planning only.

This wiki is the **entry point**. The canonical, versioned documentation lives in the repo — each page below summarizes its topic and links to the source of truth.

| | |
|---|---|
| App | https://yatraflow-blond.vercel.app |
| Repo | https://github.com/hasnaina955/Yatraflow |
| Docs index | [docs/README.md](https://github.com/hasnaina955/Yatraflow/blob/main/docs/README.md) |
| Plan of record | [ROADMAP.md](https://github.com/hasnaina955/Yatraflow/blob/main/ROADMAP.md) |
| Release history | [CHANGELOG.md](https://github.com/hasnaina955/Yatraflow/blob/main/CHANGELOG.md) |

---

## Learn (tutorials)

- **[[Getting Started]]** — create an account, plan your first trip, build the timeline. ~5 minutes.

## Do (how-to guides)

- **[[Collaborate on a Trip]]** — invite the crew, suggest stops, run decision polls.
- **[[Plan Halts and Long Drives]]** — the halt planner, vehicle profiles, fuel/EV range.
- **[[Track the Budget]]** — expenses, splits, per-category breakdowns.
- **[[Publish to Explore]]** — share your route publicly; copy others' itineraries.

## Understand (explanation)

- **[[Release Process]]** — how code flows `redesign → test → main`, and how milestones become releases.
- **[[Design Decisions]]** — why the engine is pure functions, why the store is cache-first, and other load-bearing choices.

## Look up (reference)

- **[[Architecture Overview]]** — the big picture: pages, pure lib, store, Supabase, external services.
- **[[Data Sources and Limits]]** — geocode/map/weather providers, quotas, basemap licensing.
- **[[Deployment]]** — env vars, Vercel, and how to verify a deploy is real.

---

**Maintainers:** agents and contributors — read [AGENTS.md](https://github.com/hasnaina955/Yatraflow/blob/main/AGENTS.md) (especially §6, the documentation protocol) before changing docs here or in the repo. The repo docs are canonical; keep wiki pages thin summaries that link out, so content can't drift.
