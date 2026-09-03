# Plan Halts and Long Drives

Long self-drive days get a dedicated planning system.

---

## The halt planner

On any driving day, the Timeline's travel panel lets **you** decide where to break:

1. Enter a **km point** along the route (e.g. `100`) and a **duration** (e.g. `20` min)
2. Pick a **type** — 🍽 Meal · ☕ Stretch/rest · ⛽ Fuel · 🏨 Overnight
3. Add as many halts as the ride needs

Each planned halt shows the best **real place** near that route-km (restaurant, fuel station or hotel — matched to the halt's purpose), which you can pin, or leave unpinned for a generic break at the exact route point. The **arrival clock updates live**, and **➕ Add N to the day** inserts them all in true route order through the impact preview.

## Vehicle profiles

*Share tab → Trip settings* (car/motorcycle/EV): set **fuel type, capacity and economy** and the planner derives fuel-stop cadence from your real tank range (with a 15% reserve) instead of a hard-coded interval. EVs get charging-station queries; CNG gets CNG pumps.

## Health warnings

The engine flags self-drive days pushing past ~7h of wheel time with no meal/rest halt, and every warning cites its numbers.

---

**Related:** [[Getting Started]] · [[Architecture Overview]] (how estimates work)

*Canonical doc: [CHANGELOG v0.25.0](https://github.com/hasnaina955/Yatraflow/blob/main/CHANGELOG.md) (halt planner) · [CHANGELOG v0.21.0](https://github.com/hasnaina955/Yatraflow/blob/main/CHANGELOG.md) (vehicle profiles)*
