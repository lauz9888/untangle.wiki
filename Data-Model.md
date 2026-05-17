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

Tasks are stored under the key `"tasks"` as a JSON array:

```js
localStorage.setItem('tasks', JSON.stringify(tasks.value))
```

The current energy selection is stored separately under `"currentEnergy"`:

```js
localStorage.setItem('currentEnergy', JSON.stringify(currentEnergy.value))
```

## Data migration

When the app loads, each task is passed through `migrateTask()` in `useTasks.js`. This function adds any fields that were introduced after the task was originally saved — for example, if `subtasks` or `availableFrom` didn't exist in an older version:

```js
function migrateTask(task) {
  return {
    subtasks: [],
    availableFrom: null,
    ...task            // existing fields overwrite defaults
  }
}
```

This means old tasks load safely without breaking. When adding a new field to the schema, add a default for it in `migrateTask`.

## Completed tasks

Completed tasks are **not removed** from `localStorage`. Their `completedAt` timestamp is set and they stay in the `tasks` array. The history panel queries completed tasks by their `completedAt` date to build the weekly bar chart. This means deleting a completed task also removes it from history.
