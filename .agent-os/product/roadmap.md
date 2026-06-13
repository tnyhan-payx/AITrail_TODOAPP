# Product Roadmap

## Phase 1: Core MVP

**Goal:** Deliver a fully functional single-file to-do app with CRUD, priority, due dates, and localStorage persistence.
**Success Criteria:** All features in `plan-input.md` work correctly in Chrome, Edge, and Firefox with no console errors.

### Features

- [ ] HTML structure and CSS design tokens — sidebar + main two-column layout `S`
- [ ] Add task form — title input, due date picker, priority dropdown, submit button `S`
- [ ] Task data model and localStorage read/write helpers `XS`
- [ ] Task CRUD — add (prepend), complete (toggle), delete `S`
- [ ] Task card rendering — priority border, strikethrough for done, opacity for completed `S`
- [ ] Overdue detection — due date before today shown in red for active tasks only `XS`
- [ ] Filter by status (All / Active / Done) and priority (All / High / Medium / Low) with AND logic `S`
- [ ] Sort by Due Date and Sort by Priority; completed tasks always sort last `S`
- [ ] Empty state messages — no tasks, no filter matches `XS`
- [ ] Validation UX — shake animation on empty title submit `XS`
- [ ] Sidebar summary — total, done, overdue counts `XS`
- [ ] Responsive layout — single column below 768px `XS`

### Dependencies

- Modern browser with `localStorage` and `crypto.randomUUID()` support (Chrome 92+, Edge 92+, Firefox 95+)

---

## Phase 2: Polish and Edge Cases

**Goal:** Harden UX for edge cases and improve visual refinement.
**Success Criteria:** All edge cases in spec §6 handled; no data loss on localStorage corruption.

### Features

- [ ] Guard all localStorage reads with try/catch; fall back to `[]` on parse failure `XS`
- [ ] Handle localStorage unavailable (private browsing) — in-memory fallback, no crash `XS`
- [ ] Enforce 200-char max on title via `maxlength` attribute and truncation on save `XS`
- [ ] Due-date-today not considered overdue `XS`
- [ ] Completing an overdue task removes red date styling immediately `XS`
- [ ] Focus returns to title input after task add `XS`

### Dependencies

- Phase 1 complete

---

## Phase 3: Accessibility and Browser Compatibility

**Goal:** Ensure the app is usable with keyboard and screen readers.
**Success Criteria:** Tab navigation works throughout; ARIA labels on interactive elements; passes basic axe audit.

### Features

- [ ] Keyboard navigation — all interactive elements reachable by Tab `S`
- [ ] ARIA labels on checkbox, delete button, filter radios `S`
- [ ] Focus management after delete (move to next task or form) `S`
- [ ] High-contrast color check for priority tokens `XS`

### Dependencies

- Phase 1 complete

---

## Phase 4: Extended Features

**Goal:** Add quality-of-life features requested by users without breaking the single-file constraint.
**Success Criteria:** Features added without external dependencies; file stays self-contained.

### Features

- [ ] Edit task title and due date inline `M`
- [ ] Drag-and-drop manual reordering `L`
- [ ] Export tasks as JSON download `S`
- [ ] Import tasks from JSON file `S`
- [ ] Dark mode toggle using CSS custom property swap `S`

### Dependencies

- Phase 1 and Phase 2 complete

---

## Phase 5: Distribution

**Goal:** Make the app easy to share and discover.
**Success Criteria:** One-click open from a hosted URL; README with usage instructions.

### Features

- [ ] Host on GitHub Pages `XS`
- [ ] README with screenshot, usage, and localStorage note `S`
- [ ] Minified/optimized single-file build (optional) `M`

### Dependencies

- Phase 1 complete; GitHub repository created
