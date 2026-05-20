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

## Overdue tasks

When a task's due date has passed, a persistent **!** alert icon appears in the top-right corner of the card. Clicking it opens the edit form and displays an encouraging prompt between the energy selector and the date pickers, nudging you to commit to a realistic new due date. The message clears when you save or cancel.

## Editing a task

Click the pencil (✎) icon on any task card to open the edit form. All fields can be changed after creation.

## Subtasks

Add subtasks when a task has multiple steps. Each subtask has a checkbox. The task card shows a progress bar (e.g. "2 / 5") so you can see how far through you are without opening the edit form.

## Completing tasks

Click the checkmark (✓) on a task card to mark it done. A celebration message pops up for 3.5 seconds (click anywhere to dismiss early). Completed tasks move to the history store and are used for the weekly chart.

When the completion updates the streak to a milestone day (1, 3, 7, 30, 90, 180, or 365), a special milestone message is shown instead of the usual random celebration — it stays visible for 5 seconds to let the achievement land. Subsequent completions on the same day show regular celebration messages.

## History panel

Click the **History** button in the header to open the history panel. It shows:

- A bar chart of tasks completed each week for the past 4 weeks
- A "best week ever" callout with the count and date range

## Encouragement

Click the **Encourage Me** button in the header to get a gentle, low-pressure message as a 5-second toast. There are 100 messages, picked at random, written with a neurodivergent audience in mind — validating effort, normalising off days, no toxic positivity.

## Tough Love

Click the **Tough Love** button in the header (next to Encourage Me) to get a firm-but-kind anti-procrastination push as a bottom-centre toast. There are 100 messages that cut through avoidance without being cruel — things like "The hardest part is starting. You've stalled long enough" or "Waiting for motivation? It shows up after you start, not before."

The toast can be clicked to dismiss early. The two toast types are **mutually exclusive**: opening one dismisses the other.

## Streak tracker

A flame icon and day count in the header shows how many consecutive days you've completed at least one task. The counter increments on the first completion of each new day and resets to 0 if a full active day passes with nothing completed. The icon glows when the streak is active.

Reaching a streak milestone (1, 3, 7, 30, 90, 180, or 365 days) triggers a special celebration message that acknowledges the achievement specifically.

## Settings

Click the cog icon to open the settings panel.

**About** — opens a plain-language feature summary.

**Streak** — three independent exclusion rules for the streak counter:

| Setting | Effect |
|---------|--------|
| **Exclude weekends** | Saturday and Sunday are skipped entirely — no completion required and completions on those days don't increment the count |
| **Exclude UK bank holidays** | England and Wales public holidays (2024–2028) are treated the same way as excluded weekends |
| **Streak freeze** | Pauses the streak until a chosen date. Days up to and including that date don't count as gaps and don't increment. The first active day after the freeze date is the next required completion |

All three rules are independent and can be combined in any combination.

## Persistence

Everything saves to `localStorage` automatically. There's no account, no server, and no sync — your tasks stay in the browser you used to create them. Clearing browser data will erase your tasks.

## Accessibility

- All interactive elements are keyboard-accessible
- Energy buttons and chart have ARIA labels
- Celebration, encouragement, and tough love messages include a hidden `aria-live` region for screen readers
- Supports light and dark mode automatically via `prefers-color-scheme`
