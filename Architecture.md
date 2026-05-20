# Architecture

## Overview

Untangle is a Vue 3 single-page application. There is no backend — all state is stored in `localStorage` and managed by composables.

```
src/
├── main.js                  # Vue app entry point
├── App.vue                  # Root component
├── style.css                # Global styles and CSS custom properties
├── components/
│   ├── AppLogo.vue
│   ├── EnergySelector.vue
│   ├── TaskBoard.vue
│   ├── TaskColumn.vue
│   ├── TaskCard.vue
│   ├── HistoryPanel.vue
│   ├── SettingsPanel.vue
│   ├── CelebrationPopup.vue
│   ├── EncouragementToast.vue
│   └── ToughLoveToast.vue
├── composables/
│   ├── useTasks.js          # Core state — tasks and energy
│   ├── useStreak.js         # Streak counter, exclusion rules, settings
│   ├── useCelebration.js    # Celebration popup state and milestone messages
│   ├── useEncouragement.js  # Encouragement toast state
│   ├── useToughLove.js      # Tough Love toast state
│   └── useDragDrop.js       # HTML5 + touch drag logic for task cards
└── constants/
    └── energy.js            # Energy level and column definitions
```

## State management: singleton composables

The key architectural decision is that composable state lives at **module level** — outside the function body. This means every component that calls `useTasks()` shares the same reactive refs. No Pinia, no Vuex, no prop drilling.

```js
// useTasks.js — simplified
const tasks = ref([])         // module-level: shared across all callers
const currentEnergy = ref(null)

export function useTasks() {
  return { tasks, currentEnergy, addTask, deleteTask, ... }
}
```

`useStreak`, `useCelebration`, `useEncouragement`, and `useToughLove` all follow the same singleton pattern.

`useStreak` exposes `streakCount` (a computed ref) and `streakSettings` (a reactive ref persisted to localStorage). It also exports `recordCompletion()`, which `useTasks` calls inside `completeTask()`. The streak count recomputes automatically when the date rolls over, via a reactive `today` ref that a self-rescheduling `setTimeout` updates at local midnight.

## Component responsibilities

**Components are thin.** They call composable functions and render results. Business logic stays in composables.

| Component | Responsibility |
|-----------|---------------|
| `App.vue` | Mounts panels (history, settings, celebration, encouragement, tough love), renders header controls including streak display and `TaskBoard` |
| `TaskBoard.vue` | Renders three `TaskColumn` components in a grid |
| `TaskColumn.vue` | Column header, task list, add-task form, drag-and-drop zone |
| `TaskCard.vue` | Display mode + edit mode toggle for a single task; drag source |
| `EnergySelector.vue` | Header button group for current energy level |
| `HistoryPanel.vue` | Modal with bar chart of weekly completions |
| `SettingsPanel.vue` | Slide-in panel with About modal and streak settings section |
| `CelebrationPopup.vue` | Full-screen overlay popup; 3.5s auto-dismiss for regular messages, 5s for milestone messages |
| `EncouragementToast.vue` | Bottom toast, 5s auto-dismiss, `aria-live` region |
| `ToughLoveToast.vue` | Bottom toast, 5s auto-dismiss + click-to-dismiss early, `aria-live` region; mutually exclusive with `EncouragementToast` |

## Data flow

```
localStorage
     ↕ (on load / on change)
useTasks.js  ←──────────────────────────────────────────────┐
     ↓                                                       │
     ├── completeTask() ──→ useStreak.recordCompletion()     │
     │                           ↕ localStorage              │
TaskBoard → TaskColumn → TaskCard (display)                  │
                      → TaskCard (edit) ─── updateTask() ───┘
```

`useTasks` watches `tasks` with `{ deep: true }` and writes to `localStorage` on every change. On initialisation it reads from `localStorage` and runs each task through `migrateTask()` to add any fields that were introduced after the task was first saved.

`useStreak` stores streak data and settings in their own `localStorage` keys. It watches `streakSettings` with `{ deep: true }` and persists on every change.

## Drag and drop

Drag logic is encapsulated in `useDragDrop.js` (`useTaskDrag`), which handles two independent mechanisms:

**HTML5 drag (desktop/mouse):** `TaskCard` calls `useTaskDrag` which sets the dragged task's ID on `dataTransfer`. `TaskColumn` handles `dragover`/`drop` directly and calls `moveTaskToColumn()`. An `enterCount` counter on the drop zone avoids false `dragleave` events when the cursor moves over a child element.

**Touch drag (mobile):** `useTaskDrag` listens for `touchstart`/`touchmove`/`touchend` on the card. On move threshold, it clones the card as a fixed-position ghost element that follows the finger. On release, `document.elementsFromPoint()` identifies the column under the touch point and calls `moveTaskToColumn()`. A module-level `activeTouchDragId` ref prevents two simultaneous touch drags.

## Styling

`style.css` defines CSS custom properties for the full colour palette, updated automatically by `prefers-color-scheme`. Energy levels each have four tokens (border accent, badge background, badge text, active state). Shared button utilities (`.btn-primary`, `.btn-secondary`, `.btn-subtle`) are used across components. No CSS framework or preprocessor.
