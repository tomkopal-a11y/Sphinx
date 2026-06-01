# CLAUDE.md — Sphinx Repository

## Project Overview

This repository contains a single-file, self-contained interactive infographic for the **SPHINX Platform** — a knowledge management system that captures, validates, and grows organisational expertise. The deliverable is `index.html`, which can be opened directly in any modern browser with no build step.

## Repository Structure

```
Sphinx/
├── index.html    # The entire application (HTML + CSS + JavaScript)
└── CLAUDE.md     # This file
```

There are no source directories, build scripts, package managers, or compiled assets. Everything lives in `index.html`.

## Technology Stack

All dependencies are loaded from public CDNs at runtime — nothing is installed locally.

| Dependency | Purpose | CDN |
|---|---|---|
| Tailwind CSS | Utility-first styling | `cdn.tailwindcss.com` |
| Chart.js | Bar and doughnut charts | `cdn.jsdelivr.net/npm/chart.js` |
| Google Fonts — Inter | Typography (400/500/600/700/800) | `fonts.googleapis.com` |
| Vanilla JS | Interactivity, chart orchestration | — |

## Running the Application

Open `index.html` directly in a browser — no server required:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

A simple HTTP server also works and avoids any CORS edge cases:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

There is no build step, no `npm install`, and no compilation.

## Application Structure (`index.html`)

The file is ~295 lines organised top-to-bottom:

| Lines | Block | Description |
|---|---|---|
| 1–9 | Comments | Architecture rationale and visualisation choices |
| 10–51 | `<head>` | CDN imports, Inter font, inline CSS |
| 52–174 | `<body>` — HTML | Four content sections + footer |
| 176–290 | `<script>` | Chart.js setup, filter logic, tooltip helper |

### Content Sections

1. **Hero** — Title and platform tagline
2. **Core Knowledge Lifecycle** — Three-step process flow (Create → Approve → Learn) with hover tooltips revealing persona context
3. **A Platform Built for People** — Three-column persona cards: Philippe (Creator), Bob (Learner), Jane (Approver)
4. **Measuring the Impact** — Interactive bar chart (quarterly progress) + static doughnut chart (content status); bar chart data switches via dropdown

### User Personas

| Persona | Role | Core Need |
|---|---|---|
| **Philippe** | Creator | Author and submit knowledge records in multiple formats |
| **Bob** | Learner | Follow structured learning paths; use AI summarisation |
| **Jane** | Approver | Process the "My Approvals" queue; track pending vs. approved |

## Colour Palette — Brilliant Blues

| Token | Hex | Usage |
|---|---|---|
| Primary dark | `#00449E` | Headings, footer background, brand |
| Primary mid | `#0073D4` | Accent icons, chart dataset |
| Primary light | `#00A2FF` | Secondary chart dataset |
| Primary button | `#005CB9` | Content velocity chart |
| Background | `#f8fafc` | Page body |
| Text | `slate-700` (Tailwind) | Body copy |

## Coding Conventions

### HTML
- Semantic sectioning with `<section>` elements
- Tailwind utility classes for all layout and spacing
- Custom classes only when Tailwind cannot express the rule (`.chart-container`, `.step`, `.step-tooltip`)
- No external CSS files — custom styles live in the single `<style>` block in `<head>`

### CSS
- Tailwind utility-first; add custom CSS only in the `<style>` block, never inline `style=""` attributes
- Responsive breakpoint: `md:` (≥ 768px) for single-column → multi-column transitions
- Chart containers use explicit `height` in the `<style>` block (Canvas requires a fixed height; Tailwind alone is insufficient)
- Tooltip visibility controlled via `.step:hover .step-tooltip` (CSS-only hover; no JS required)

### JavaScript
- Vanilla JS only — no frameworks, no imports
- All code inside a single `DOMContentLoaded` listener
- `wrapLabels(label)` — pure utility; wraps long strings at 16 characters for Chart.js axis labels
- `createOrUpdateCharts()` — destroys and recreates both charts on each call to avoid stale canvas state; called once on load and again on every `change` event from the dropdown
- Chart data objects (`skillData`, `contentData`, `statusData`) are module-level constants; do not mutate them
- `tooltipTitleCallback` is a shared plugin config object spread into each chart's `options`

### Constraints from design comments (lines 1–9)
- **No SVG graphics** — use HTML/CSS shapes or emoji instead
- **No Mermaid.js** — use HTML/CSS for diagrams
- Narrative top-down layout; do not restructure into a report/dashboard grid

## Making Changes

### Updating chart data
Edit the `skillData`, `contentData`, or `statusData` constant objects in `<script>`. `createOrUpdateCharts()` reads them fresh on each call, so no other code needs changing.

### Adding a new persona card
Duplicate one of the three `<div class="bg-white p-8 ...">` blocks inside the personas `<section>` and adjust the grid from `md:grid-cols-3` to `md:grid-cols-4` (or whatever the new count requires).

### Changing colours
Update the hex values in the chart dataset `backgroundColor` arrays and the Tailwind arbitrary-value classes (e.g., `text-[#00449E]`, `bg-[#00449E]`).

### Adding a new chart filter option
1. Add a new `<option value="...">` to the `#progress-filter` select
2. Add a corresponding data object (same shape as `skillData`)
3. Add a branch in `createOrUpdateCharts()` to select it

## Testing

There is no automated test suite. Validate changes by opening `index.html` in a browser and checking:

- [ ] All four sections render without layout breaks at mobile (375px) and desktop (1280px) widths
- [ ] Hovering each lifecycle step shows the correct tooltip and hides it on mouse-out
- [ ] The "Skill Growth" and "Content Velocity" dropdown options each render the correct bar chart
- [ ] The doughnut chart tooltip shows correct percentages
- [ ] No console errors (open DevTools → Console)

## Git Workflow

The active development branch is `claude/claude-md-docs-UhZYx`. Push changes there:

```bash
git add index.html CLAUDE.md
git commit -m "your message"
git push -u origin claude/claude-md-docs-UhZYx
```

There is no CI pipeline. Merge to `main` manually after browser verification.

## Deployment

The file is static HTML — any static hosting service works:

- **GitHub Pages**: push to `main` and enable Pages in repository settings
- **Netlify / Vercel**: drag-and-drop `index.html` or connect the repository
- **Local**: open `index.html` directly

No environment variables, secrets, or server-side logic exist.
