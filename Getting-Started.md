# Getting Started

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- npm (comes with Node)

## Installation

```bash
git clone https://github.com/lauz9888/untangle.git
cd untangle
npm install
```

## Running locally

```bash
npm run dev
```

Opens at `http://localhost:5173`. Vite's hot module replacement (HMR) reloads the browser on every save — no manual refresh needed.

## Production build

```bash
npm run build       # outputs to dist/
npm run preview     # serve the production build locally
```

## Git hooks

Running `npm install` automatically installs git hooks via `scripts/install-hooks.sh`:

- **post-merge** — kills the dev server when you pull or merge
- **post-checkout** — starts the dev server when you switch branches (skipped inside git worktrees)

These keep the dev server in sync with whatever branch you're on. You can run `npm run dev` manually at any time.

## First use

1. Open `http://localhost:5173`
2. Add a task to any column using the **+ Add a task** form at the bottom of each column
3. Set your current energy level in the header — tasks requiring more energy will dim automatically
4. Use the **Encourage me** button if you need a nudge
