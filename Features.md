# Features

## Three-column board

Tasks live in one of three columns:

| Column | Purpose |
|--------|---------|
| **Now** | Today's focus — what you're actually doing |
| **Next** | Upcoming tasks you're aware of |
| **Future** | Parked ideas with no immediate pressure |

Move tasks between columns with the **← →** arrow buttons on each card, or drag and drop.

## Energy levels

Every task can be tagged with an energy level:

| Level | Meaning |
|-------|---------|
| **Tiny** | Almost no effort — a two-minute thing |
| **Small** | Low energy required |
| **Medium** | Needs reasonable focus |
| **Large** | High effort or deep concentration |

### Energy filtering

Set your current energy level in the header. Any task that requires *more* energy than you currently have fades to low opacity — it's still there, just visually stepped back so you can focus on what's actually realistic right now.

## Creating a task

Each column has a **+ Add a task** form at the bottom. You can set:

- **Title** (required)
- **Energy level**
- **Due date** — shown as a chip on the card; turns red when overdue
- **Available from** — hides the task from view until a future date
- **Subtasks** — a checklist of smaller steps

## Editing a task

Click the pencil (✎) icon on any task card to open the edit form. All fields can be changed after creation.

## Subtasks

Add subtasks when a task has multiple steps. Each subtask has a checkbox. The task card shows a progress bar (e.g. "2 / 5") so you can see how far through you are without opening the edit form.

## Completing tasks

Click the checkmark (✓) on a task card to mark it done. A celebration message pops up for 3.5 seconds. Completed tasks move to the history store and are used for the weekly chart.

## History panel

Click the chart icon in the header to open the history panel. It shows:

- A bar chart of tasks completed each week for the past 4 weeks
- A "best week ever" callout with the count and date range

## Encouragement

Click the **Encourage me** button in the header to get a gentle, low-pressure message as a 5-second toast. There are 100 messages, picked at random, written with a neurodivergent audience in mind — validating effort, normalising off days, no toxic positivity.

## Tough Love

Click the **Tough Love** button in the header (between Encourage Me and History) to get a firm-but-kind anti-procrastination push as a bottom-centre toast. There are 100 messages that cut through avoidance without being cruel — things like "The hardest part is starting. You've stalled long enough" or "Waiting for motivation? It shows up after you start, not before."

The toast can be clicked to dismiss early. The two toast types are **mutually exclusive**: opening one dismisses the other.

## Settings / About

Click the cog icon to open the settings panel, then **About** to see a feature summary.

## Persistence

Everything saves to `localStorage` automatically. There's no account, no server, and no sync — your tasks stay in the browser you used to create them. Clearing browser data will erase your tasks.

## Accessibility

- All interactive elements are keyboard-accessible
- Energy buttons and chart have ARIA labels
- Celebration, encouragement, and tough love messages include a hidden `aria-live` region for screen readers
- Supports light and dark mode automatically via `prefers-color-scheme`
