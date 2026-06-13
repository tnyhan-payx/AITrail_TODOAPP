# AITrail To-Do App

A lightweight, single-file to-do application built with vanilla HTML, CSS, and JavaScript. No frameworks, no build tools, no dependencies.

## Features

- **Add tasks** with a title, optional due date, and priority (High / Medium / Low)
- **Complete and delete** tasks with a single click
- **Filter** tasks by status (All / Active / Done) and priority — filters combine with AND logic
- **Sort** tasks by due date or priority; completed tasks always sort to the bottom
- **Overdue indicator** — active tasks past their due date display the date in red
- **Persistent storage** — tasks are saved to `localStorage` and survive page refreshes
- **Responsive layout** — two-column on desktop (768px+), single-column on mobile

## Running the App

**No install or build step required.**

### Option 1 — Open directly in browser

Double-click `index.html` or use **File > Open** in any modern browser (Chrome, Edge, Firefox, Safari). `localStorage` works on `file://` URLs in Chrome and Edge.

### Option 2 — Local static server (recommended)

```bash
npx serve .
```

Open [http://localhost:3000](http://localhost:3000). Requires Node.js v24+. No `npm install` needed.

## Project Structure

```
AITrail_ToDoApp/
├── index.html          # Entire application (HTML + CSS + JS)
├── plan-input.md       # Full feature specification (source of truth)
├── README.md
└── tests/              # Manual browser-based test pages
    ├── task1-layout.test.html
    ├── task2-form.test.html
    ├── task3-crud.test.html
    ├── task4-render.test.html
    └── task5-events.test.html
```

The entire app lives in `index.html`. There is no `package.json`, no `node_modules`, and no build output.

## Data Model

Tasks are stored under the `localStorage` key `"todo-app-tasks"` as a JSON array.

| Field | Type | Description |
|---|---|---|
| `id` | string | UUID, immutable |
| `title` | string | Non-empty, max 200 chars |
| `status` | string | `"todo"` or `"done"` |
| `priority` | string | `"high"`, `"medium"`, or `"low"` |
| `dueDate` | string \| null | ISO 8601 date, e.g. `"2025-09-15"` |
| `createdAt` | string | ISO 8601 datetime, set on creation |
| `completedAt` | string \| null | ISO 8601 datetime, set when completed |

## Tech Stack

| Concern | Technology |
|---|---|
| Markup | HTML5 |
| Styles | Inline CSS with custom properties |
| Logic | Vanilla ES2020+ JavaScript |
| Storage | `localStorage` |
| Runtime | Any modern browser |
