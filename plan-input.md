# To-Do App Spec
## Single HTML File Implementation

---

## 1. Task Data Model

Each task is a plain JS object stored in localStorage as a JSON array.

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `id` | string | yes | `crypto.randomUUID()` | Set on creation, never changed |
| `title` | string | yes | none | Non-empty, max 200 chars |
| `status` | string | yes | `"todo"` | Enum: `"todo"` or `"done"` |
| `priority` | string | yes | `"medium"` | Enum: `"high"`, `"medium"`, `"low"` |
| `dueDate` | string | no | `null` | ISO 8601 date string, e.g. `"2025-09-15"` |
| `createdAt` | string | yes | current timestamp | ISO 8601 datetime, set on creation |
| `completedAt` | string | no | `null` | ISO 8601 datetime, set when status changes to done |

### Example task object

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "title": "Review Q3 budget proposal",
  "status": "todo",
  "priority": "high",
  "dueDate": "2025-09-10",
  "createdAt": "2025-09-01T14:32:00.000Z",
  "completedAt": null
}
```

---

## 2. localStorage Schema

Single key: `"todo-app-tasks"`  
Value: JSON-stringified array of task objects.

On page load, read and parse this key. If missing or unparseable, initialize to an empty array and write it back.

On every state change (add, complete, delete), immediately re-serialize and write the full array back to the same key.

---

## 3. Layout

Two-column layout on desktop (768px and wider). Single-column stacked layout on mobile.

```
+---------------------------+------------------------------------------+
|  SIDEBAR (260px)          |  MAIN AREA                               |
|                           |                                          |
|  [ App title / logo ]     |  +--------------------------------------+|
|                           |  |  ADD TASK FORM                       ||
|  Summary                  |  |  [ Title input................... ]  ||
|  - X tasks total          |  |  [ Due date ] [ Priority v ] [Add]   ||
|  - X done                 |  +--------------------------------------+|
|  - X overdue              |                                          |
|                           |  Sort by: [ Due date ] [ Priority ]      |
|  Filter by Status         |                                          |
|  ( ) All                  |  +--------------------------------------+|
|  ( ) Active               |  |  TASK LIST                           ||
|  ( ) Done                 |  |                                      ||
|                           |  |  [ ] High priority task       !  x   ||
|  Filter by Priority       |  |      Due: Sep 10 (overdue)           ||
|  ( ) All                  |  |                                      ||
|  ( ) High                 |  |  [ ] Medium priority task        x   ||
|  ( ) Medium               |  |      Due: Sep 20                     ||
|  ( ) Low                  |  |                                      ||
|                           |  |  [x] Completed task              x   ||
+---------------------------+  +--------------------------------------+|
```

---

## 4. Visual Design Rules

### Color palette

| Token | Value | Used for |
|---|---|---|
| `--bg` | `#f8f9fa` | Page background |
| `--surface` | `#ffffff` | Cards, sidebar, form |
| `--border` | `#e2e8f0` | Dividers, input borders |
| `--text-primary` | `#1a202c` | Main text |
| `--text-muted` | `#718096` | Secondary text, metadata |
| `--accent` | `#4f46e5` | Buttons, active filters, focus rings |
| `--priority-high` | `#e53e3e` | High priority border, overdue date text |
| `--priority-medium` | `#d69e2e` | Medium priority border |
| `--priority-low` | `#38a169` | Low priority border |
| `--done-opacity` | `0.45` | Opacity for completed tasks |

### Typography

Single font stack: `system-ui, -apple-system, sans-serif`. No external font load.

| Element | Size | Weight |
|---|---|---|
| App title | 18px | 700 |
| Task title | 15px | 500 |
| Metadata (date, priority) | 13px | 400 |
| Section labels | 11px uppercase | 600 |
| Buttons | 14px | 500 |

### Task card rules

- Each task renders as a card with a 3px left border colored by priority
- High priority: `--priority-high` border
- Medium priority: `--priority-medium` border
- Low priority: `--priority-low` border
- Completed tasks: entire card at `--done-opacity`, title has strikethrough
- Overdue tasks (status is `"todo"` and `dueDate` is before today): due date text rendered in `--priority-high`
- Overdue completed tasks: treated as completed only, no red date

---

## 5. User Interactions

### Add a task

- Title input is required. If empty on submit, shake the input and do nothing.
- Due date is optional. Date picker input, no past-date restriction.
- Priority defaults to medium. Dropdown with options: High, Medium, Low.
- On submit: create task object, prepend to array (newest first), save to localStorage, re-render list, clear form inputs, return focus to title input.

### Complete a task

- Checkbox on the left of each task card.
- On check: set `status` to `"done"`, set `completedAt` to current timestamp, save, re-render.
- On uncheck: set `status` to `"todo"`, set `completedAt` to `null`, save, re-render.

### Delete a task

- Small delete button (x icon) on the right of each task card.
- No confirmation dialog. Delete immediately on click.
- On delete: remove from array, save, re-render.

### Filter by status

- Radio buttons in sidebar: All, Active, Done.
- Default: All.
- Filters are applied client-side on render, not stored in localStorage.

### Filter by priority

- Radio buttons in sidebar: All, High, Medium, Low.
- Default: All.
- Can be combined with status filter. Both filters apply simultaneously (AND logic).

### Sort

- Two sort buttons above the task list: Due Date, Priority.
- Default sort: Due Date.
- Due date sort: tasks with a due date sorted ascending (soonest first), tasks with no due date at the bottom.
- Priority sort: High first, then Medium, then Low.
- Completed tasks always sort to the bottom regardless of sort mode.
- Active sort button is visually highlighted with `--accent` color.

---

## 6. Edge Cases

| Scenario | Behavior |
|---|---|
| No tasks exist | Show an empty state message in the main area: "No tasks yet. Add one above." |
| Active filters produce no results | Show: "No tasks match your current filters." |
| Title input is empty on submit | Shake animation on the input field, no task created |
| localStorage is unavailable | Catch the error silently, app works in-memory for the session, no crash |
| localStorage value is corrupted JSON | Catch parse error, initialize to empty array, overwrite the bad value |
| Task title is longer than 200 chars | Truncate to 200 chars on save (enforce via maxlength attribute on input) |
| Due date is today | Not considered overdue. Overdue means strictly before today. |
| Overdue task is marked complete | Remove overdue styling. Treat as a normal completed task. |
| All tasks are filtered out by a filter combo | Show the "no tasks match" empty state |

---

## 7. File Structure

Single file: `index.html`

Internal structure, in order, with comment headers:

1. `<meta>` tags and `<title>`
2. CSS custom properties (variables)
3. CSS reset and base styles
4. CSS layout (sidebar + main)
5. CSS component styles (task card, form, filters, buttons)
6. CSS animations (shake for empty submit)
7. HTML markup (sidebar, main area, task list container)
8. JS: constants and state (`let tasks = []`, current filter state)
9. JS: localStorage read/write helpers
10. JS: task CRUD functions (add, complete, delete)
11. JS: filter and sort logic
12. JS: render functions (renderTask, renderList, renderSummary)
13. JS: event listeners
14. JS: init (load from localStorage, initial render)

---

*Spec approved. Ready to build.*
