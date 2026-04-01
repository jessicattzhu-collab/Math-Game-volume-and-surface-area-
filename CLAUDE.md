# CLAUDE.md — AI Assistant Guide

## Project Overview

**Math Game: Volume and Surface Area** is an educational web game designed to help students practice calculating the volume and surface area of 3D geometric shapes (e.g., cubes, rectangular prisms, cylinders, spheres, cones, pyramids).

This repository was initialized with an Apache 2.0 license but contains no application code yet. This document guides AI assistants in developing and maintaining the project consistently.

---

## Repository State (as of 2026-04-01)

- **Status:** Early-stage / greenfield — no source files exist yet
- **License:** Apache 2.0
- **Default branch:** `main`
- **Active dev branch:** `claude/add-claude-documentation-kpIaI`

---

## Intended Tech Stack

Since no technology choices have been committed yet, the recommended approach for this type of project is:

- **Vanilla HTML/CSS/JavaScript** — no build tool required; maximizes portability and ease of contribution
- Single-page application (no routing library needed)
- No backend required — all game logic runs client-side
- No external dependencies unless strictly necessary

If the project grows to need a build step, prefer **Vite** with plain JS (no framework).

---

## Suggested Project Structure

```
Math-Game-volume-and-surface-area-/
├── index.html          # Entry point
├── style.css           # Global styles
├── main.js             # App bootstrap / game controller
├── shapes/
│   ├── cube.js         # Volume & surface area formulas for cube
│   ├── cylinder.js
│   ├── sphere.js
│   ├── cone.js
│   ├── pyramid.js
│   └── rectangularPrism.js
├── ui/
│   ├── question.js     # Renders a question with a 3D shape diagram
│   ├── feedback.js     # Shows correct/incorrect feedback
│   └── scoreboard.js   # Tracks and displays score
├── assets/
│   └── images/         # Shape diagrams or icons (SVG preferred)
├── LICENSE
└── CLAUDE.md
```

---

## Core Game Logic Conventions

### Shape Modules (`shapes/*.js`)

Each shape module must export two functions:

```js
// shapes/cube.js
export function volume({ side }) {
  return side ** 3;
}

export function surfaceArea({ side }) {
  return 6 * side ** 2;
}
```

- Parameters are always a **single destructured object** (named dimensions)
- Functions must be **pure** — no side effects, no DOM access
- All values are assumed to be positive numbers; no validation needed inside shape modules

### Question Generation

- Randomly pick a shape and a question type (`volume` or `surfaceArea`)
- Randomly generate dimension values (integers in a reasonable range, e.g., 1–20)
- Round answers to 2 decimal places for display
- Always show the formula alongside the answer in feedback

### Scoring

- +1 point per correct answer
- No penalty for incorrect answers
- Display current score and total questions attempted

---

## Code Style

- **Plain ES6+ modules** (`import`/`export`) — no CommonJS
- **2-space indentation**
- **Single quotes** for strings
- Descriptive variable names; no single-letter variables except loop counters
- No `var` — use `const` by default, `let` only when reassignment is needed
- Keep functions small and focused (single responsibility)
- No comments for self-evident code; add a comment only when the logic is non-obvious

---

## Development Workflow

### Running Locally

Since this is plain HTML/JS, open `index.html` directly in a browser, or use a simple dev server:

```bash
npx serve .
# or
python3 -m http.server 8080
```

No build step is required.

### Adding a New Shape

1. Create `shapes/<shapeName>.js` with `volume()` and `surfaceArea()` exports
2. Import it in the question generator
3. Add its name, dimension labels, and formula strings to the shape registry

### Making Changes

- Work on feature branches; never commit directly to `main`
- Commit messages should be imperative mood: `Add cylinder shape module`, `Fix surface area formula for cone`
- Keep commits focused — one logical change per commit

### Git Branch

The active development branch for AI-assisted work is:
```
claude/add-claude-documentation-kpIaI
```

Push all changes to this branch:
```bash
git push -u origin claude/add-claude-documentation-kpIaI
```

---

## Math Reference

| Shape              | Volume Formula                        | Surface Area Formula                          |
|--------------------|---------------------------------------|-----------------------------------------------|
| Cube               | s³                                    | 6s²                                           |
| Rectangular Prism  | l × w × h                            | 2(lw + lh + wh)                               |
| Cylinder           | π r² h                               | 2π r² + 2π r h                                |
| Sphere             | (4/3) π r³                           | 4π r²                                         |
| Cone               | (1/3) π r² h                         | π r (r + √(r² + h²))                          |
| Square Pyramid     | (1/3) × base² × h                    | base² + 2 × base × slant height              |

Use `Math.PI` for π. Do not hardcode approximations like `3.14`.

---

## Accessibility & UX

- Use semantic HTML (`<main>`, `<section>`, `<button>`, `<label>`)
- Ensure keyboard navigability
- Color choices must meet WCAG AA contrast ratio
- Feedback messages must be readable by screen readers (`aria-live` regions)

---

## What NOT to Do

- Do not add a framework (React, Vue, etc.) without explicit instruction
- Do not add a bundler/transpiler unless the project outgrows plain modules
- Do not store game state in a backend — keep everything client-side
- Do not add analytics, ads, or third-party scripts
- Do not commit `node_modules` or any build artifacts
