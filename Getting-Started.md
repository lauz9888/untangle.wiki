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

`npm install` automatically installs the git hooks (`post-checkout`, `post-merge`, `post-commit`, `pre-push`) via the `prepare` script.

## Running locally

```bash
npm run dev
```

Opens at `http://localhost:5173`. Vite's hot module replacement (HMR) reloads the browser on every save — no manual refresh needed.

If you're working inside a Claude Code session, the dev server starts automatically on the first file edit — you don't need to run this manually.

## Production build

```bash
npm run build       # outputs to dist/
npm run preview     # serve the production build locally
```

## Making changes

The development workflow is documented in [Developer Workflow](Developer-Workflow). If you're using Claude Code, sending it a change request starts the automated pipeline automatically. If you're working manually, the same page covers the manual path, QA approval, bug tracking, and the guardrails that protect the shared repository.

## First use

1. Open `http://localhost:5173`
2. Add a task to any column using the **+ Add task** button at the bottom of each column
3. Set your current energy level in the header — tasks requiring more energy will dim automatically
4. Use the **Encourage Me** button if you need a nudge
