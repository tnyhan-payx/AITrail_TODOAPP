# Spec Requirements Document

> Spec: core-mvp-todo-app
> Created: 2026-06-12
> Status: Planning

## Overview

Build the complete Phase 1 MVP to-do application as a single self-contained `index.html` file. The app provides task CRUD, priority levels, due dates, status filtering, sorting, and localStorage persistence — all with no external dependencies, no build step, and no server required.

## User Stories

### Managing Daily Tasks

As a developer or knowledge worker, I want to add, prioritize, and complete tasks in a fast, distraction-free interface, so that I can track my work without signing up for a service or leaving my browser.

**Workflow:**
1. User opens `index.html` in any modern browser.
2. User types a task title, optionally sets a due date and priority, then submits.
3. The task appears at the top of the list with a color-coded priority border.
4. User checks the checkbox to mark a task done; it moves to the bottom with strikethrough and reduced opacity.
5. User clicks the × button to permanently delete a task.
6. Tasks survive page refresh — all state is stored in `localStorage`.

### Filtering and Finding Tasks

As a user with many tasks, I want to filter by status and priority and sort by due date or priority level, so that I can focus on what matters right now.

**Workflow:**
1. User selects "Active" in the status filter to hide completed tasks.
2. User selects "High" in the priority filter to see only urgent items.
3. Both filters apply simultaneously (AND logic).
4. User toggles sort between Due Date (soonest first) and Priority (High → Low).
5. Completed tasks always appear at the bottom regardless of sort mode.

## Spec Scope

1. **HTML structure and CSS** — Two-column desktop layout (sidebar 260px + main), single-column below 768px, all CSS custom property design tokens from spec
2. **Add task form** — Title input (required, max 200 chars), optional due date picker, priority dropdown (High/Medium/Low, default Medium), submit button
3. **Task data model and localStorage** — Flat JS array of task objects with `id`, `title`, `status`, `priority`, `dueDate`, `createdAt`, `completedAt`; read/write on every mutation with try/catch fallback
4. **Task CRUD** — Add (prepend to array), complete/uncomplete (toggle status + completedAt), delete (remove from array); save + re-render after every mutation
5. **Task card rendering** — 3px left border by priority color, strikethrough + opacity for done tasks, overdue date in red for active tasks only
6. **Filter and sort logic** — Status filter (All/Active/Done) × Priority filter (All/High/Medium/Low) with AND logic; sort by Due Date ascending or Priority (High→Medium→Low); completed tasks always last
7. **Sidebar summary** — Live counts: total tasks, done, overdue
8. **Empty states** — "No tasks yet. Add one above." and "No tasks match your current filters." messages
9. **Validation UX** — Shake animation on empty title submit; no task created; focus returns to title after successful add
10. **Responsive layout** — Single-column stacked layout below 768px breakpoint

## Out of Scope

- Task editing (title or due date changes after creation)
- Drag-and-drop reordering
- Dark mode
- Import/export
- Any backend, authentication, or network requests
- Past-date restriction on the due date picker

## Expected Deliverable

1. A single `index.html` file that opens in Chrome, Edge, and Firefox with no console errors
2. Tasks added in the form appear immediately in the list and persist after page refresh
3. Status and priority filters combine correctly; sort modes work as specified
4. Overdue active tasks show the due date in red; completed tasks do not
5. Empty title submit triggers shake animation and creates no task
6. Layout collapses to single column below 768px
7. `localStorage` key `"todo-app-tasks"` is updated after every add/complete/delete
