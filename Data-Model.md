# Data Model

## Task schema

```js
{
  id:            string,   // UUID
  title:         string,   // required
  column:        'now' | 'next' | 'future',
  energy:        null | 'tiny' | 'small' | 'medium' | 'large',
  dueDate:       null | string,  // 'YYYY-MM-DD'
  availableFrom: null | string,  // 'YYYY-MM-DD'
  subtasks: [
    {
      id:    string,   // UUID
      title: string,
      done:  boolean
    }
  ],
  createdAt:   number,  // Date.now() timestamp (ms)
  completedAt: null | number
}
```

## Energy ranks

Energy levels have a numeric rank used for capacity comparison:

| Level | Rank |
|-------|------|
| `tiny` | 1 |
| `small` | 2 |
| `medium` | 3 |
| `large` | 4 |

A task is "over capacity" when its energy rank is greater than the current energy rank. Over-capacity tasks render at reduced opacity.

## localStorage

Tasks are stored under the key `"untangle-tasks"` as a JSON array:

```js
localStorage.setItem('untangle-tasks', JSON.stringify(tasks.value))
```

The current energy selection is stored separately under `"untangle-energy"`:

```js
localStorage.setItem('untangle-energy', currentEnergy.value ?? '')
```

## Data migration

When the app loads, each task is passed through `migrateTask()` in `useTasks.js`. This function adds any fields that were introduced after the task was originally saved — for example, if `subtasks` or `availableFrom` didn't exist in an older version:

```js
function migrateTask(task) {
  return {
    energy: null,
    dueDate: null,
    availableFrom: null,
    subtasks: [],
    completedAt: null,
    ...task            // existing fields overwrite defaults
  }
}
```

This means old tasks load safely without breaking. When adding a new field to the schema, add a default for it in `migrateTask`.

## Streak data

Streak state is stored under two separate keys, managed entirely by `useStreak.js`.

**`"untangle-streak"`** — current streak count and the date of the last completion:

```js
{
  count:             number,  // current streak length in days
  lastCompletedDate: string | null  // 'YYYY-MM-DD', local time
}
```

**`"untangle-streak-settings"`** — user-configured exclusion rules:

```js
{
  excludeWeekends:     boolean,
  excludeBankHolidays: boolean,
  freezeUntil:         null | string  // 'YYYY-MM-DD'
}
```

`freezeUntil` excludes all days on or before that date from gap detection and from completion recording. Setting it to `null` disables the freeze.

## Completed tasks

Completed tasks are **not removed** from `localStorage`. Their `completedAt` timestamp is set and they stay in the `tasks` array. The history panel queries completed tasks by their `completedAt` date to build the weekly bar chart. This means deleting a completed task also removes it from history.
