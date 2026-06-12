# Copilot Instructions

Trust these instructions. Only search the codebase if something here is incomplete or appears incorrect.

---

## Project Summary

This is a **single-file, vanilla HTML/CSS/JavaScript To-Do application**. The entire application lives in one file: `index.html`. There are no external dependencies, no frameworks, no build tools, and no package manager. Data persists in the browser's `localStorage` under the key `"todo-app-tasks"`.

The authoritative feature specification is `plan-input.md` in the repo root. Consult it for data model details, UI behavior, edge cases, and visual design rules before implementing anything.

---

## Repository Layout

```
AITrail_ToDoApp/
├── .github/
│   └── copilot-instructions.md   # This file
├── plan-input.md                  # Full feature specification (source of truth)
└── index.html                     # Entire application: HTML + CSS + JS
```

**There is no `package.json`, no `node_modules`, no build output directory, and no test runner.**

---

## Tech Stack

| Concern | Technology |
|---|---|
| Markup | HTML5 |
| Styles | Inline CSS (CSS custom properties / variables) |
| Logic | Vanilla ES2020+ JavaScript (no transpilation) |
| Storage | `localStorage` |
| Runtime | Any modern browser (Chrome, Edge, Firefox, Safari) |
| Node.js (dev) | v24+ (only needed to run a local static server) |

---

## Running the Application

**No build step is required.** There are two ways to run the app:

### Option 1 — Open directly in browser (simplest)
Double-click `index.html` or open it via `File > Open` in any modern browser.  
`localStorage` works fine with `file://` URLs in Chrome and Edge.

### Option 2 — Local static server (recommended for development)
```bash
npx serve .
```
Validated: `npx serve` (version 14.2.6) works with Node.js v24+. The server starts on port 3000 by default. Open `http://localhost:3000` in a browser.

**Do not run `npm install` first** — there is no `package.json`. Run `npx serve .` directly.

---

## Build, Lint, and Test

| Step | Command | Notes |
|---|---|---|
| Build | *(none)* | No compilation needed |
| Lint | *(none)* | No linter configured |
| Unit tests | *(none)* | No test framework |
| Validation | Open in browser | Manually verify against spec |

**There is no CI pipeline and no GitHub Actions workflow.** Validation is manual: open `index.html` in a browser and verify features against `plan-input.md`.

---

## `index.html` Internal Structure

The spec (`plan-input.md` §7) defines the required internal section order. Always maintain this order:

1. `<meta>` tags and `<title>`
2. CSS custom properties (design tokens / variables)
3. CSS reset and base styles
4. CSS layout (sidebar + main two-column layout)
5. CSS component styles (task card, form, filters, buttons)
6. CSS animations (`@keyframes shake` for empty-submit validation)
7. HTML markup (sidebar, main area, task list container)
8. JS: constants and state (`let tasks = []`, filter state object)
9. JS: `localStorage` read/write helpers
10. JS: task CRUD functions (add, complete, delete)
11. JS: filter and sort logic
12. JS: render functions (`renderTask`, `renderList`, `renderSummary`)
13. JS: event listeners
14. JS: init (load from `localStorage`, initial render)

---

## Key Architecture Facts

- **State is a flat array** of task objects held in `let tasks = []`. There is no framework state management.
- **Re-render on every mutation**: after any add/complete/delete, always call `save()` (writes to `localStorage`) then `renderList()` and `renderSummary()`.
- **Filters are ephemeral**: status filter and priority filter are UI state only — never written to `localStorage`.
- **Sort is UI state**: default sort is Due Date. Completed tasks always sort to the bottom regardless of sort mode.
- **Task IDs** use `crypto.randomUUID()`. Never mutate an existing `id`.
- **localStorage key**: `"todo-app-tasks"` (exact string). Guard all reads with try/catch and fall back to `[]` on parse failure.

## Task Data Model

```js
{
  id:          String,  // crypto.randomUUID(), immutable
  title:       String,  // non-empty, max 200 chars (enforced via maxlength + truncation)
  status:      String,  // "todo" | "done"
  priority:    String,  // "high" | "medium" | "low"
  dueDate:     String|null,  // ISO 8601 date e.g. "2025-09-15", or null
  createdAt:   String,  // ISO 8601 datetime, set on creation
  completedAt: String|null   // ISO 8601 datetime set when done, else null
}
```

## CSS Design Tokens (do not invent new values)

| Variable | Value |
|---|---|
| `--bg` | `#f8f9fa` |
| `--surface` | `#ffffff` |
| `--border` | `#e2e8f0` |
| `--text-primary` | `#1a202c` |
| `--text-muted` | `#718096` |
| `--accent` | `#4f46e5` |
| `--priority-high` | `#e53e3e` |
| `--priority-medium` | `#d69e2e` |
| `--priority-low` | `#38a169` |
| `--done-opacity` | `0.45` |

Sidebar is fixed at `260px`. Desktop breakpoint is `768px` (below which layout becomes single-column).

---

## Validation Checklist

After making changes, manually verify in a browser:

1. App loads without console errors.
2. Tasks can be added, completed, and deleted.
3. `localStorage` key `"todo-app-tasks"` is updated after each mutation (inspect via DevTools > Application > Local Storage).
4. Status and priority filters combine correctly (AND logic).
5. Sort by Due Date and Sort by Priority work; completed tasks always sort last.
6. Empty title submit triggers shake animation, no task is created.
7. Overdue active tasks show due date in red (`--priority-high`); completed tasks do not.
8. Responsive layout collapses to single column below 768px.
