# Spec Tasks

> Spec: core-mvp-todo-app
> Reference: `.agent-os/specs/2026-06-12-core-mvp-todo-app/spec.md`

## Tasks

- [x] 1. HTML skeleton, CSS design tokens, and layout
  - [x] 1.1 Write tests for layout: verify sidebar is 260px, main area exists, two-column layout renders on desktop
  - [x] 1.2 Add `<!DOCTYPE html>`, `<meta>` tags, `<title>`, and internal section comment headers in required order
  - [x] 1.3 Define all CSS custom properties (`--bg`, `--surface`, `--border`, `--text-primary`, `--text-muted`, `--accent`, `--priority-high`, `--priority-medium`, `--priority-low`, `--done-opacity`)
  - [x] 1.4 Write CSS reset and base styles (box-sizing, margin, font stack)
  - [x] 1.5 Write CSS layout: sidebar fixed at 260px, main area flex-grow, `@media (max-width: 768px)` single-column collapse
  - [x] 1.6 Write HTML markup: sidebar container, main container, task list container, sort button row
  - [x] 1.7 Verify all tests pass

- [x] 2. Add task form and CSS component styles
  - [x] 2.1 Write tests for form: title input has maxlength=200, priority dropdown defaults to "medium", form submits on button click, form submits on Enter in title field
  - [x] 2.2 Write CSS component styles for task cards (3px left border, typography sizes/weights per spec), form, filter radios, and buttons
  - [x] 2.3 Write CSS `@keyframes shake` animation and `.shake` utility class
  - [x] 2.4 Write HTML for add task form: title input, due date picker, priority dropdown (High/Medium/Low), Add button
  - [x] 2.5 Write HTML for sidebar: app title, summary section, filter-by-status radios (All/Active/Done), filter-by-priority radios (All/High/Medium/Low)
  - [x] 2.6 Verify all tests pass

- [x] 3. Task data model, localStorage helpers, and CRUD
  - [x] 3.1 Write tests for CRUD: addTask prepends to array, completeTask toggles status and sets completedAt, deleteTask removes by id, save/load round-trips through localStorage, corrupted localStorage falls back to []
  - [x] 3.2 Define JS constants and state: `let tasks = []`, filter state object (`statusFilter`, `priorityFilter`), sort state variable
  - [x] 3.3 Write `loadTasks()` — read and parse `"todo-app-tasks"` from localStorage with try/catch fallback to `[]`
  - [x] 3.4 Write `save()` — serialize `tasks` to localStorage with try/catch (silent in-memory fallback)
  - [x] 3.5 Write `addTask(title, dueDate, priority)` — build task object with `crypto.randomUUID()`, prepend to `tasks`, call `save()`
  - [x] 3.6 Write `toggleComplete(id)` — find task, toggle `status` between `"todo"` / `"done"`, set/clear `completedAt`, call `save()`
  - [x] 3.7 Write `deleteTask(id)` — filter task out of array, call `save()`
  - [x] 3.8 Verify all tests pass

- [x] 4. Filter, sort, and render logic
  - [x] 4.1 Write tests for filter/sort: status filter narrows results, priority filter narrows results, both combined use AND logic, due-date sort orders soonest first with nulls last, priority sort orders high→medium→low, completed tasks always sort last
  - [x] 4.2 Write `getFilteredSorted()` — apply `statusFilter` and `priorityFilter` (AND logic), then sort: completed tasks last; within active, sort by due date ascending (nulls last) or priority order per current sort mode
  - [x] 4.3 Write `renderTask(task)` — return an HTML string for one task card: checkbox, title (strikethrough if done), due date (red if overdue active), priority badge, delete button; card opacity via `--done-opacity` if done; 3px left border color by priority
  - [x] 4.4 Write `renderList()` — call `getFilteredSorted()`, inject task cards into the list container; show "No tasks yet. Add one above." if `tasks` is empty; show "No tasks match your current filters." if filtered result is empty but `tasks` is not
  - [x] 4.5 Write `renderSummary()` — compute and display total, done count, and overdue count (active tasks with dueDate strictly before today)
  - [x] 4.6 Verify all tests pass

- [x] 5. Event listeners, validation UX, and init
  - [x] 5.1 Write tests for events: empty title submit triggers shake and creates no task, valid submit creates task and clears form, checkbox toggle calls toggleComplete, delete button calls deleteTask, filter radios update state and re-render, sort buttons update state and re-render, focus returns to title after add
  - [x] 5.2 Write form submit handler: trim title, if empty add `.shake` class and return; else call `addTask`, `renderList`, `renderSummary`, clear form, return focus to title input
  - [x] 5.3 Remove `.shake` class on `animationend` event of the title input
  - [x] 5.4 Write delegated click handler on task list container: handle checkbox change (call `toggleComplete`), handle delete button click (call `deleteTask`); call `renderList` and `renderSummary` after each
  - [x] 5.5 Write change handlers on status and priority filter radios to update filter state and call `renderList`
  - [x] 5.6 Write click handlers on sort buttons to update sort state, toggle active button styling, and call `renderList`
  - [x] 5.7 Write init: call `loadTasks()`, assign to `tasks`, call `renderList()` and `renderSummary()`
  - [x] 5.8 Verify all tests pass and manually validate the full checklist from `plan-input.md` in a browser
