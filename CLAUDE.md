# CLAUDE.md — AI Assistant Guide for Luna's Shape Quest

## Project Overview

**Luna's Shape Quest** is a single-file browser game where a cat named Luna battles monsters by correctly solving 3D geometry questions (volume and surface area). It is a self-contained educational math game targeting middle-school students.

- **License:** Apache 2.0
- **Tech stack:** Vanilla HTML/CSS/JavaScript — one file (`index.html`), no build tools, no dependencies (only Google Fonts CDN)
- **Entry point:** `index.html` — open directly in a browser or serve with `python3 -m http.server`

---

## File Structure

The entire game lives in a **single HTML file** with three embedded sections:

```
index.html
├── <style>          — All CSS (variables, animations, component styles)
├── <body>           — HTML screens (start, game, end) + canvas overlay
└── <script>         — All JavaScript game logic
```

There are no other source files. Do not split the file without being explicitly asked to.

---

## Architecture: Screens

Three mutually exclusive screens are toggled by adding/removing the `.active` CSS class:

| Screen ID      | Description                              |
|----------------|------------------------------------------|
| `#startScreen` | Mode selector and start button           |
| `#gameScreen`  | HUD, shop, arena, question card, answers |
| `#endScreen`   | Final results and restart button         |

Transition helpers: `showStart()`, `startGame()`, `showEnd()`, `startNextRound()`.

---

## Campaign Structure

The game runs as a **3-round campaign** that auto-advances on completion:

| Round | `gameMode` value | Focus              |
|-------|------------------|--------------------|
| 1     | `'volume'`       | Volume only        |
| 2     | `'surface'`      | Surface area only  |
| 3     | `'both'`         | Mixed              |

Each round has **50 questions** across **5 stages** (10 questions per stage, `Q_PER_STAGE = 10`).

Stage progression is determined by `getStage()` which uses `Math.floor(qAnswered / Q_PER_STAGE) + 1`.

---

## Key Game State Variables

```js
coins          // current coin balance (persisted via localStorage)
level          // Luna's level (currently cosmetic)
streak         // consecutive correct answers (resets on wrong)
catHp          // Luna's HP (starts at 3, max 3)
monHp          // current monster's HP
qAnswered      // total questions answered this round (0-50)
correctCount   // correct answers this round
campaignRound  // 1, 2, or 3
currentStage   // 1-5, derived from qAnswered
shapeMode      // 'simple' | 'complex'
simpleStreak   // correct-in-a-row for expert unlock (resets on wrong)
expertWrongCount // wrong answers in expert mode (3 → demote to simple)
answered       // true after current question is answered (gate)
reviving       // true while phoenix pet revive animation plays
```

---

## Question Generation (`genQ`)

`genQ()` returns a question object with: `{shape, type, dims, answer, qText, shapeHTML, unit, choices}`.

### Shape Pools

```js
const SIMPLE_SHAPES  = ['cube','rect_prism','sphere','cylinder','cone'];
const COMPLEX_SHAPES = ['cone_on_cube','cyl_on_rect','cube_hole','hemi_cyl'];
```

Complex shapes are used only when `shapeMode === 'complex'`.

### Expert Mode Unlock/Demotion

- **Unlock:** 5 consecutive correct answers → `shapeMode = 'complex'` (shown via `showModeUnlock()`)
- **Stage 4+ forces expert mode** regardless of streak
- **Demotion:** 3 wrong answers in expert mode → `shapeMode = 'simple'` (shown via `showDemotionBanner()`)

### Number Pools (`EASY` object)

All dimension values are drawn from the `EASY` object to keep mental math manageable:

```js
const EASY = {
  cubeSides: [1,2,3,4,5],
  rectL/W/H: [1-6],
  sphereR: [1,2,3,4],
  cylR: [1,2,3], cylH: [2,3,4,5,6,10],
  coneR: [3,4], coneH: [4,3],   // always 3-4-5 Pythagorean triple → slant=5
};
```

### Pi Convention

`PI = 3.14` (a named constant, **not** `Math.PI`). This is intentional — matches the value students use in class. Do not change this to `Math.PI`.

### Answer Choices (`genChoices`)

Generates 3 wrong answers that look like plausible arithmetic mistakes (±10–40% variations, "forgot one part" values). Wrong answers are **not** simple multiples of the correct answer.

### Anti-Repeat System

`_recentQFingerprints` stores the last 8 question fingerprints (`shape~type~dim:val|...`). `genQ` retries up to 15 times to avoid repeating a recent question.

---

## Monsters (`MONSTER_STAGES`)

15 monsters organized in 5 stages of 3 each:

```js
const MONSTER_STAGES = [
  [ {name:'Cube Goblin', emoji:'👺', baseHp:50,  stage:1}, ... ],  // Stage 1
  [ {name:'Cone Witch',  emoji:'🧙', baseHp:100, stage:2}, ... ],  // Stage 2
  ...
];
```

Monster HP = `m.baseHp + currentStage * 20`. The defeat bonus = `currentStage * 15 + stage * 10` (×1.5 for boss — last monster in each stage group).

`spawnMonster()` selects the next monster in the current stage group and resets pet consumables (wolf shield, phoenix revive).

---

## Weapons

6 weapons in the `WEAPONS` array, each with a unique canvas FX:

| ID        | Icon | Cost | Damage | FX function       |
|-----------|------|------|--------|-------------------|
| `paw`     | 🐾   | 0    | 15     | `spawnPawFX`      |
| `wand`    | 🪄   | 30   | 25     | `spawnWandFX`     |
| `sword`   | ⚔️   | 70   | 38     | `spawnSwordFX`    |
| `bow`     | 🏹   | 120  | 50     | `spawnBowFX`      |
| `axe`     | 🪓   | 200  | 70     | `spawnAxeFX`      |
| `trident` | 🔱   | 350  | 95     | `spawnTridentFX`  |

Damage is multiplied by 2 when `streak >= streakThreshold` (3 normally, 2 with Unicorn pet).

---

## Pets

6 pets with passive or triggered abilities:

| ID        | Power          | Trigger                                   |
|-----------|----------------|-------------------------------------------|
| `bunny`   | `heal`         | +1 HP every 3 consecutive correct answers |
| `phoenix` | `revive`       | Revives Luna once per battle on death (sacrifices itself) |
| `dragon`  | `bonus_dmg`    | +20 damage every correct answer           |
| `fairy`   | `coin_boost`   | +50% coins per correct answer             |
| `wolf`    | `shield`       | Blocks 1 monster attack per enemy         |
| `unicorn` | `double_streak`| Streak bonus activates at 2 (not 3)       |

Phoenix state: `p.used`, `p.sacrificed`. Wolf state: `p.shieldsLeft`. These reset each `spawnMonster()` call (except `sacrificed` which is permanent until game restart).

---

## Wardrobe & Luna SVG

Luna's appearance is built dynamically by `buildLunaSVG(preview)`. The outfit state is tracked in the `lunaOutfit` object:

```js
var lunaOutfit = {
  skin, hair, dress, top, bottom, eyelash, glasses, accessory
};
```

Each category maps to an item from the `WARDROBE` array. `applyOutfitToLuna()` rebuilds the SVG in the arena. `updateLunaPreview()` updates the small preview in the shop wardrobe tab.

**Important:** `renderWardrobe()` builds the wardrobe grid entirely with DOM methods (no `innerHTML +=`) to preserve event listeners. Do not change this pattern.

---

## Canvas FX Engine

A lightweight particle system runs on `#fxCanvas` (fixed, full-screen, `z-index:998`):

- `particles[]` — array of particle objects with `update()` and `draw(ctx)` methods
- `runLoop()` — `requestAnimationFrame` loop; auto-stops when `particles` is empty
- `startLoop()` — kick-starts the loop if not already running
- `flashArena(color, maxAlpha, duration)` — flashes `#screenFlash` overlay
- `screenShake()` — brief CSS transform shake on `.arena`

FX functions follow the pattern `spawnXxxFX(x, y)` and push objects into `particles[]`, then call `startLoop()`.

---

## Coin Persistence

```js
saveCoins()   // localStorage.setItem('lunaCoins', coins)
loadCoins()   // localStorage.getItem('lunaCoins'), falls back to _savedCoins
resetSavedCoins()  // removes item, resets _savedCoins
```

Coins carry over between campaign runs. `startGame()` loads saved coins via `loadCoins()`.

---

## CSS Conventions

All colors are CSS custom properties on `:root`:

```css
:root {
  --sky, --panel, --border, --gold, --accent, --mint,
  --lavender, --blue, --white, --soft
}
```

Key class patterns:
- `.screen` / `.screen.active` — screen visibility toggle
- `.ans-btn.correct` / `.ans-btn.wrong` — answer state
- `.cat-wrap.attacking` / `.cat-wrap.hurt` / `.cat-wrap.dying` — Luna animation states
- `.monster-wrap.attacking` / `.monster-wrap.dying` — monster animation states
- `.weapon-card.equipped` / `.pet-card.active-pet` — shop selection state

3D shapes use CSS `transform-style: preserve-3d` and `@keyframes spinY`.

---

## Utility Functions

```js
$('id')         // document.getElementById shorthand
rnd(a, b)       // random integer in [a, b] inclusive
r2(n)           // round to 2 decimal places
pick(arr)       // random element from array
pickFresh(arr)  // alias for pick() (legacy name, same function)
r(v)            // Math.round(v * 10) / 10 (1 decimal place, used in genChoices)
```

---

## Development Workflow

### Running Locally

```bash
# Option 1: Python (no install needed)
python3 -m http.server 8080

# Option 2: Node serve
npx serve .

# Option 3: Just open index.html directly in a browser
```

### Making Changes

All changes are in `index.html`. The structure is:
1. `<style>` — CSS (edit existing selectors, add new ones at the bottom)
2. `<body>` — HTML structure (screens, arena, shop UI)
3. `<script>` — JS (organized in commented sections: `// --- CANVAS FX ENGINE ---`, `// --- GAME DATA ---`, etc.)

### Git Branch

Active development branch: `claude/add-claude-documentation-kpIaI`

```bash
git push -u origin claude/add-claude-documentation-kpIaI
```

---

## What NOT to Change Without Explicit Instruction

- **`PI = 3.14`** — intentional for student-friendly math; do not replace with `Math.PI`
- **`renderWardrobe()` DOM construction pattern** — uses `createElement`/`appendChild` to preserve event listeners; do not convert to `innerHTML +=`
- **`EASY` number pools** — chosen for mental-math friendliness; keep values small
- **Single-file architecture** — do not split into separate JS/CSS files unless explicitly asked
- **The 3-4-5 Pythagorean triple for cones** — `r ∈ {3,4}`, `h ∈ {3,4}`, `slant = 5` — this ensures the slant height is always a whole number

---

## Common Pitfalls

- `answered` gate: always check `if(answered) return;` in `checkAns` — do not bypass
- `reviving` gate: `nextQ()` returns early if `reviving === true` — phoenix animation must complete first
- Shop render: `renderShop()` and `renderPets()` must be called after any state change visible in the shop
- Stage transitions: `checkStageTransition()` is called at the start of `nextQ()`, not at question-answer time
- Monster HP reset: `spawnMonster()` also resets wolf shield and phoenix revive state — any new consumable pets must add reset logic there
