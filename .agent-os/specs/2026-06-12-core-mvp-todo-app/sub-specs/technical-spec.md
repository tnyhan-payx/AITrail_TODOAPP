# Technical Specification

This is the technical specification for the spec detailed in `.agent-os/specs/2026-06-12-core-mvp-todo-app/spec.md`

## Technical Requirements

- **Single file:** All HTML, CSS, and JavaScript must live in one `index.html` file. No external stylesheet, script, or image references.
- **Internal section order** (enforced via comment headers): meta/title → CSS variables → CSS reset → CSS layout → CSS components → CSS animations → HTML markup → JS constants/state → JS localStorage helpers → JS CRUD → JS filter/sort → JS render functions → JS event listeners → JS init.
- **Task ID generation:** Use `crypto.randomUUID()`. Never mutate an existing `id`.
- **State:** A flat `let tasks = []` array. No framework state management. Re-render on every mutation by calling `save()` then `renderList()` and `renderSummary()`.
- **localStorage key:** Exact string `"todo-app-tasks"`. Wrap all reads in try/catch; fall back to `[]` on missing key or parse failure. Wrap writes in try/catch; silently continue in-memory if storage is unavailable.
- **Filter state:** `statusFilter` and `priorityFilter` are JS variables, never written to localStorage.
- **Default sort:** Due Date. Active sort button highlighted with `--accent`.
- **Due Date sort:** Tasks with a date sorted ascending (soonest first); tasks without a date at the end of the active group.
- **Priority sort order:** high=0, medium=1, low=2.
- **Completed tasks:** Always sorted to the bottom regardless of sort mode.
- **Overdue detection:** `dueDate` is strictly before today's date string (`new Date().toISOString().split('T')[0]`). Tasks with `status === 'done'` are never considered overdue.
- **Title validation:** `maxlength="200"` on the input. Truncate to 200 chars on save as a belt-and-suspenders guard.
- **Shake animation:** CSS `@keyframes shake` applied to the title input via a temporary class on failed submit. Remove the class after animation ends (`animationend` event).
- **Date display:** Format due dates as human-readable (e.g., "Jun 10") using `Date.prototype.toLocaleDateString` with `{ month: 'short', day: 'numeric' }`. Pass the date string with an explicit UTC offset to avoid off-by-one day issues (`new Date(dueDate + 'T00:00:00')`).
- **Priority dropdown default:** `value="medium"` pre-selected.
- **Design tokens:** Use only the CSS custom properties defined in the spec. Do not introduce new color or spacing values.
- **Breakpoint:** `@media (max-width: 768px)` collapses to single-column layout.
- **Browser target:** Chrome 92+, Edge 92+, Firefox 95+, Safari 15+ (all support `crypto.randomUUID` and CSS custom properties).

## External Dependencies

None. The application uses only browser-native APIs.
