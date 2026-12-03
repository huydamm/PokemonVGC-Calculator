<div align="center">

# Pokémon Damage Calculator

**A faster way to run damage numbers for Gen 9 OU and Pokémon Champions.**

If you've used the Pokémon Showdown calculator, you know the grind: every time
you want to check a matchup you re-type the opponent's spread, ability, item, and
moves by hand, guessing the set you're up against. I got tired of that. So this
calculator does the busywork for you. Paste your team once, drag a Pokémon into a
slot, and the other side fills itself in with the set people *actually* run. Less
data entry, more time spent reading the rolls that matter, all on the same
engine that powers the official Showdown calculator.

### [▶ Live demo](https://vgccalc.app/)

[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Vitest](https://img.shields.io/badge/tested%20with-Vitest-6E9F18?logo=vitest&logoColor=white)](https://vitest.dev/)
[![engine](https://img.shields.io/badge/engine-%40smogon%2Fcalc-2A2A2A)](https://github.com/smogon/damage-calc)

<img src="docs/screenshot.png" alt="Damage calculator showing an auto-filled Garchomp defender and a Knock Off damage roll" width="900" />

</div>

---

## Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Live Battle Overlay](#live-battle-overlay-chrome-extension)
- [Mega Evolution](#mega-evolution)
- [Testing](#testing)
- [Known Limitations](#known-limitations)
- [License](#license)

## Features

Everything you already expect from a damage calculator (every move's roll range
and % of HP, KO chances, weather and terrain, screens, stat stages, status,
crits, Tera and Mega), **plus** the parts Showdown makes you do by hand:

- **Auto-fills the opponent.** Search any Pokémon and it loads the set people
  actually run (spread, ability, item, Tera, moves) from real usage stats, and
  every choice is still swappable from a dropdown labelled with its usage %.
- **Paste your team, drag to calc.** Paste a Showdown export once in the Team tab,
  then drag your Pokémon from the team strip into the attacker/defender slots
  instead of retyping them.
- **One-click Tera and Mega.** Terastallize either side with a toggle, or switch
  Mega formes from a dropdown in Champions.
- **Edit any spread by hand.** Adjust EVs and nature directly for quick what-ifs.
  Champions uses its Stat Point system (0 to 32 per stat, 66 total) instead of EVs.
- **Battle-style result.** Pick a move from the attacker's move menu and the
  defender's HP bar drains to the damage range, right above the Pokémon, with
  the exact rolls, % and KO chance beside it.
- **Spread moves done right.** In Doubles, moves that hit both foes (Earthquake,
  Heat Wave, Rock Slide) take the 0.75x spread reduction and are tagged in the move
  menu. When only one target is left, tick "Spread move hits 1 target" on the Field
  tab to drop it.
- **Bulk heatmap.** For the featured move, the Heatmap tab shows a colour-banded
  grid of how much HP and defensive investment the defender needs to survive the hit.
- **Pick your format.** Gen 9 OU, Pokémon Champions, or VGC 2026. Game type,
  level, and legal Megas adjust automatically.

> **Example:** paste your team, drag in **Incineroar** as the attacker, then type
> *"Garchomp"* for the defender. It instantly loads Garchomp's most-used
> spread/item/moves and shows what each of Incineroar's moves does to it.

## Quick Start

> Requires Node.js 18+.

```bash
npm install      # install dependencies
npm run dev      # start the dev server at http://localhost:5173
```

### Other scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server with HMR. |
| `npm run build` | Type-check and produce a minified, tree-shaken production build. |
| `npm run preview` | Serve the production build locally. |
| `npm test` | Run the unit / integration suite (Vitest). |
| `npm run prove` | Verify the engine wiring against the bundled Showdown engine. |
| `npm run smoke` | Drive the full UI through its tabs in headless Chrome and assert results render with zero console errors (dev server must be running). `WIDTH=375 HEIGHT=667 TOUCH=1 npm run smoke` emulates a phone and also fails on tap targets under 44px or form controls under 16px. |

## Usage

1. Pick a **version** in the top-right selector (Gen 9 OU, Pokémon Champions, or
   VGC 2026).
2. In the **Team** tab, paste a Showdown team export.
3. In the **Calc** tab, fill the **Attacker** and **Defender**: drag a sprite from
   the team strip into a slot (or use the ⚔ / 🛡 buttons in the Team tab), and
   **search a Pokémon** in the other slot to auto-fill its common competitive set.
   Each slot's **Set** and **Spread** tabs hold its editors.
4. Set weather, terrain, screens, stat stages and status in the **Field** tab.
   Active effects show as chips on the Calc tab.
5. Pick a move in the attacker's **move menu** (or click a row in the Moves
   table): the defender's **HP bar** drains to show the damage range, % of HP,
   KO chance and the Showdown description, right above the Pokémon. Switch to
   **Heatmap** for the bulk grid.

## Tech Stack

**Vite + React + TypeScript.** Vite provides fast HMR and a Rollup production
build that minifies (esbuild) and tree-shakes `@smogon/calc`, whose data tables
are large. The app imports the engine's `@smogon/calc/dist/adaptable` entry so it
reads data from a single shared `@pkmn/dex` generation rather than the engine's
bundled tables, so dex data is never shipped twice. React suits the drag-driven,
many-small-panels UI; `@dnd-kit` provides drag-and-drop with a keyboard fallback.

| Concern | Library | Location |
| --- | --- | --- |
| Damage engine | [`@smogon/calc`](https://github.com/smogon/damage-calc) (adaptable entry) | `src/services/calc.ts` |
| Dex / forme data (single source) | [`@pkmn/dex`](https://github.com/pkmn/ps) + `@pkmn/data` | `src/services/data.ts` |
| Team-paste parsing | [`@pkmn/sets`](https://github.com/pkmn/ps) | `src/services/team.ts` |
| Opponent sets + usage stats | [`@pkmn/smogon`](https://github.com/pkmn/smogon) | `src/services/sets.ts` |
| Pokémon sprites + item icons | [`@pkmn/img`](https://github.com/pkmn/img) | `src/services/sprites.ts` |
| Format discovery (data.pkmn.cc) | native `fetch` | `src/services/formats.ts` |

## Architecture

A thin, UI-independent **service layer** wraps the engine, data, parsing, and
network access; React components consume it. Each service is testable on its own.

```
src/
├── services/
│   ├── data.ts         # the single shared Gen 9 Generation (with Megas re-admitted)
│   ├── calc.ts         # @smogon/calc/adaptable wrapper: Pokémon/Move/Field + runCalc
│   ├── team.ts         # Showdown paste parsing, species search, forme helpers
│   ├── sets.ts         # opponent common-set builder + usage-stat fallback chain
│   ├── formats.ts      # runtime format/data discovery from data.pkmn.cc
│   ├── team-box.ts     # saved teams in localStorage: load/save/delete from the box
│   └── conditions.ts   # battle-conditions + per-Pokémon modifier model
├── components/         # RosterCard, OpponentPicker, OpponentEditor,
│                       #   ConditionsPanel, Results
└── App.tsx             # orchestration & state
```

## Live Battle Overlay (Chrome extension)

The `extension/` folder is a Chrome (Manifest V3) extension that brings the same
engine to **live Pokémon Showdown games**. It reads your active battle, shows
and shows damage both ways in an overlay.

**[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/oebpggnidkjacbldjboackpjjajlclai)** (free).

<div align="center">
<img src="docs/overlay-demo.gif" alt="The VGC Live Calc overlay next to a live Pokémon Champions battle on Showdown: damage numbers fill in each turn, update after a Mega Evolution, and refresh when a Pokémon faints and a new one switches in" width="900" />
<br /><br />
<img src="docs/overlay.png" alt="The overlay's Your moves tab in the pixel theme: Golisopod and Sneasler's moves against Mega Staraptor and Incineroar, with damage % ranges and KO labels" width="420" />
</div>

- **Reads the live board.** Both active Pokémon, HP, boosts, weather, terrain,
  side conditions, plus your full team's exact stats (from the battle's request
  data) and the opponent's previewed species, updating every turn.
- **Every move, both directions.** Two tabs, **Your moves** and **Their moves**,
  each a compact grid: the attacking side's moves down the side (status moves
  included), the Pokémon on the field across the top, damage % and a KO tag in
  each cell. The opponent's hidden set is inferred from usage stats and tightens
  as the battle reveals item, ability, moves, and Tera; guessed sets carry an
  `EST` tag. Spread moves drop the 0.75x on their own when only one target is left.
- **Same look as the calculator.** The overlay uses the web app's pixel theme
  (fonts bundled in the extension, no network request for them) inside a shadow
  root, so it never restyles Showdown and Showdown never restyles it.

The extension reuses the app's `src/services/` calc, data, and set-inference
layer, so it stays in sync with the calculator.

```bash
npm run build:ext     # bundle the extension into extension/dist
npm run smoke:ext     # preview the built overlay on the real Showdown page (headless Chrome, SHOTS=<dir> for screenshots)
```

To run a local build, load it from `chrome://extensions` (enable Developer mode, then **Load unpacked**
and pick the `extension/` folder). Both the extension and the web calculator are free.

### Releasing

CI runs typecheck, tests, both builds and the extension zip on every PR and push, and
GitHub Pages only deploys when it passes. To ship a new extension version:

```bash
npm test && npm run typecheck && npm run build:ext && npm run smoke:ext   # local, needs network
# bump "version" in extension/manifest.json, commit
git tag ext-vX.Y.Z && git push && git push --tags
# approve the chrome-web-store deployment in GitHub Actions, then wait for store review
```

## Mega Evolution

Megas are an alternate forme: selecting one feeds the Mega species to the calc,
which applies post-Mega stats and force-overwrites the ability automatically.
`@pkmn/data`'s Gen 9 layer hides Megas (they don't exist in Scarlet/Violet), so
`data.ts` re-admits Mega/Primal formes for Champions, and availability is
detected from the data layer at runtime, so the calculator lights up new Megas
as the data source adds them.

Verified against live data:

- The newer Champions Megas **are** present and calculable, e.g. Pyroar-Mega
  (Fire Mane), Glimmora, Baxcalibur, Floette, Dragalge, Eelektross, Scovillain.
- Reg M-D adds Mega Heatran, Mega Latias/Latios and one Mega per Tatsugiri forme
  (Tatsugirinite). Megas whose base is off the Champions roster (Darkrai-Mega,
  Zeraora-Mega) stay out of the data, and resolution degrades to the base forme.
- The classic Megas absent from Champions' legal pool (Sceptile, Blaziken,
  Swampert, Mawile, Salamence, Metagross) still resolve in the data layer.

## Testing

```bash
npm test
```

The suite covers the opponent set-suggestion **fallback chain** (mocked fetch
reaches each tier and never throws on missing data), **Mega forme resolution**
(present formes apply post-Mega stats/ability; absent formes degrade safely),
**known damage calcs** verified against the bundled Showdown engine (including a
Charizard-Mega-Y example), **team-paste parsing** of a realistic export with a
Mega, and **battle-conditions → Field** wiring. `npm run smoke` additionally
drives the real UI in headless Chrome and fails on any console error.

## Known Limitations

- **Champions usage comes from a fan API** (championsbattledata.com, current
  regulation). Mons it lacks fall back to data.pkmn.cc's monthly
  `gen9championsvgc2026` stats, which lag a new regulation, then SV VGC usage,
  with a surfaced note. Gen 9 OU has full live data.
- **Champions legality follows Showdown** (`data/mods/champions` at a pinned
  commit, currently Reg M-D). Bump `SD_SHA` in `scripts/gen-legal.ts` and run
  `npm run gen:legal` when a new regulation ships.
- **Champions mechanics are partly emulated.** Champions move changes (base
  power, type, slicing/punch flags, removed secondaries) and the damage-changing
  Z-A abilities (Fire Mane, Dragonize, Mega Sol, Aura Guard, Eelevate) are
  applied in Champions calcs, as is Champions' 2x Toxic Boost (engine: 1.5x; moves
  whose power the engine computes itself, like Low Kick, still get 1.5x). Approximations: Dragonize rounds at the base-power
  step; Aura Guard against Fire contact moves halves Attack rather than final
  damage; and when Mega Sol's Sun replaces Sand or Snow, the defender's lost 1.5x
  defense boost is cancelled at the base-power step. Each is off by about 1 point
  of base damage, which can reach a few percent on boosted super-effective hits
  and shift KO chances. Protect interactions (Piercing Drill, Unseen Fist) are not
  modeled; the UI flags abilities it can't apply.
- **Champions Stat Points** run on the standard EV-based engine by mapping 1 SP
  to 8 EVs, which is exact at Level 50 (where 8 EVs add 1 stat point). The one
  edge case is a maxed 32-SP stat, which lands 1 point low because the engine
  caps EVs at 252.

## License

Released under the [MIT License](LICENSE).

---

<div align="center">
<sub>Battle data by <a href="https://championsbattledata.com/">Pokémon Champions Battle Data</a> · damage mechanics by <a href="https://github.com/smogon/damage-calc">@smogon/calc</a> · dex data by <a href="https://github.com/pkmn/ps">@pkmn</a> · sprites & usage stats from Pokémon Showdown / data.pkmn.cc. Not affiliated with Nintendo, Game Freak, or The Pokémon Company.</sub>
</div>
