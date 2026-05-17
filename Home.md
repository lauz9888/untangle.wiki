# Untangle Wiki

**Untangle** is a neurodivergent-friendly, energy-aware task manager. It helps you manage overwhelm by letting you match tasks to how you actually feel — not just what's "most important".

No account required. Everything lives in your browser.

---

## Pages

| Page | What's in it |
|------|-------------|
| [Getting Started](Getting-Started) | Clone, install, run locally |
| [Features](Features) | Energy filtering, columns, subtasks, history, encouragement |
| [Architecture](Architecture) | Composables, component structure, state management |
| [Data Model](Data-Model) | Task schema, localStorage format, migration |
| [Testing](Testing) | Unit tests, E2E tests, CI setup |

---

## Quick start

```bash
git clone https://github.com/lauz9888/untangle.git
cd untangle
npm install
npm run dev
```

Opens at `http://localhost:5173`.

---

## Tech stack

- **Vue 3** (Composition API, `<script setup>`)
- **Vite** (dev server + build)
- **Vitest** (unit tests)
- **Playwright** (E2E tests)
- Plain CSS with custom properties — no UI framework
- No backend — localStorage only
