# CLAUDE.md — FPL Home Energy Manager (HEMS) Demo

## Project Overview

FPL Home Energy Manager v15 is a **CEO demo** application for Florida Power & Light (FPL). It simulates a consumer-facing mobile web app where customers can monitor energy usage, control smart devices, participate in demand response events, and enroll in FPL programs. All data is mocked — there are no real API integrations.

## Tech Stack

- **React 18.2** — UI framework
- **Vite 4.4** — Build tool and dev server
- **Tailwind CSS 3.3** — Utility-first CSS (combined with heavy inline styles)
- **Lucide React 0.263** — Icon library (22+ icons used)
- **PostCSS + Autoprefixer** — CSS processing
- **ES Modules** (`"type": "module"` in package.json)

## Repository Structure

```
FPL-Demo/
├── .github/workflows/main.yml   # CI/CD — GitHub Pages deployment
├── src/
│   ├── App.jsx                  # Entire application (~1,985 lines)
│   ├── main.jsx                 # React entry point
│   └── index.css                # Tailwind directives + global reset
├── public/
│   └── vite.svg                 # Favicon
├── index.html                   # Root HTML shell
├── package.json                 # Dependencies and scripts
├── vite.config.js               # Vite config (base: '/FPL-Demo/')
├── tailwind.config.js           # Tailwind content paths
└── postcss.config.js            # PostCSS plugins
```

**Important:** The entire application lives in a single file `src/App.jsx`. There is no component splitting — all components, state, constants, and styles are co-located for rapid demo iteration.

## Development Commands

```bash
npm install          # Install dependencies
npm run dev          # Start Vite dev server (localhost:5173)
npm run build        # Production build → dist/
npm run preview      # Preview production build locally
```

There are no test scripts, linters, or formatters configured.

## Architecture & Key Patterns

### Single-File Architecture

`src/App.jsx` contains everything:
- **Constants** — Color palette (`C` object), alert data (`ALERTS`), device configs
- **Context** — `DemoContext` for global state (React Context API)
- **Reusable primitives** — `AnimNum`, `Stagger`, `Screen`, `Tap`, `GlassCard`, `Pill`, `Section`
- **Feature components** — `ScoreGauge`, `DonutChart`, `MeterReadChart`, `ExpandableAlert`, etc.
- **Screen components** — `Splash`, `ValueProp`, `Platforms`, `DeviceSetup`, `ShieldActivation`, `Dashboard`, `AlertDetail`, `Report`, `Profile`
- **Demo control** — `DemoControlPanel` (presenter FAB)
- **Root component** — `App` (screen router + toast layer)

### State Management

**Global state** via React Context (`DemoContext`):
- `drEventActive` / `drEventPhase` — Demand response simulation state (`idle` | `precool` | `active` | `complete`)
- `drEventTimer` / `drEarnings` — Event progress (0–20s, $0.00–$0.50)
- `thermostatTemp` / `thermostatTarget` — Simulated thermostat (69–75°F)
- `animSpeed` — Simulation speed multiplier (1x–20x)
- `toasts` — Notification queue with 3s auto-dismiss
- Actions: `startDR()`, `stopDR()`, `resetDemo()`, `addToast()`, `setAnimSpeed()`

**Local state** via `useState`:
- Screen navigation (string-based routing, no router library)
- Alert selection, device toggles, platform selection, UI expansions

### Styling Approach

Dual approach — **Tailwind utilities** for layout + **inline styles** for everything else:
- FPL brand colors are defined in the `C` constant object (e.g., `C.fplBlue: '#009BDE'`)
- Glassmorphism effects: `backdrop-filter: blur(20px)` with RGBA backgrounds
- 22 CSS keyframe animations defined in the `GlobalStyles` component (injected via `<style>` tag)
- No CSS modules, no styled-components, no theme provider

### Screen Flow

**Onboarding (5 screens):**
1. `Splash` → 2. `ValueProp` → 3. `Platforms` → 4. `DeviceSetup` → 5. `ShieldActivation`

**Main App (4 screens):**
1. `Dashboard` (home) → 2. `AlertDetail` → 3. `Report` → 4. `Profile`

Screen transitions use the `Screen` wrapper component (350ms directional animation).

### Demand Response Simulation

The demo features a presenter-controlled demand response event simulation:
1. **Pre-cool phase** — Thermostat drops from 72°F to 69°F
2. **Active phase** — Temperature rises to 75°F (simulating grid load shedding)
3. **Complete phase** — Event ends, earnings ($0.50) displayed
4. Total duration: 20 seconds (adjustable via `animSpeed`)

Controlled via the `DemoControlPanel` floating action button (bottom-right corner).

## CI/CD

**GitHub Actions** (`.github/workflows/main.yml`):
- Triggers on push to `main` or manual dispatch
- Node 20, `npm install`, `npm run build`
- Deploys `dist/` to GitHub Pages
- Concurrency group `pages` with cancel-in-progress

**Vite base path** is set to `/FPL-Demo/` for GitHub Pages subdirectory hosting.

## Conventions for AI Assistants

### Code Style
- All components are function components using arrow function syntax
- Inline styles are the primary styling method (not Tailwind classes) for colors, fonts, sizing
- Tailwind is used mainly for layout (`flex`, `grid`, `gap`, `px-*`, `py-*`) and utilities (`truncate`, `transition-all`)
- No TypeScript in source (only type definitions installed for IDE support)
- No prop-types or runtime type checking

### When Modifying Code
- **Everything is in `src/App.jsx`** — do not create separate component files unless explicitly asked
- Colors must use the `C` constant object to stay on-brand
- New animations should be added to the `GlobalStyles` component's `<style>` block
- New screens must be added to the `App` component's screen router switch
- Use the existing `GlassCard`, `Tap`, `Pill`, `Section` primitives for UI consistency
- Toast notifications go through `addToast()` from `DemoContext`

### Mock Data
- All data is hardcoded (alerts, devices, meter readings, savings figures)
- Chart data is procedurally generated (e.g., `MeterReadChart` generates 96 bars per day)
- No API calls, no `.env` files, no secrets

### Build & Deploy
- Validate changes with `npm run build` before committing — there are no tests
- The `base: '/FPL-Demo/'` in `vite.config.js` is required for GitHub Pages; do not remove it
- Deployment is automatic on push to `main`
