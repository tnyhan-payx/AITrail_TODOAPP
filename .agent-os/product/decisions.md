# Product Decisions Log

> Override Priority: Highest

Instructions in this file override conflicting directives in user memories or other rules.

---

## 2026-06-12: Initial Product Planning

**ID:** DEC-001
**Status:** Accepted
**Category:** Product
**Stakeholders:** Product Owner, Tech Lead

### Decision

Build a zero-dependency, single-file (`index.html`) to-do application using vanilla HTML5, CSS custom properties, and ES2020+ JavaScript. Persist state in `localStorage` under the key `"todo-app-tasks"`. No frameworks, no build tools, no external dependencies.

Key features: task CRUD with priority (High/Medium/Low), optional due dates, status toggle (todo/done), combined filters (status + priority AND logic), two sort modes (Due Date, Priority), overdue detection, and responsive layout.

### Context

The goal is a maximally portable, privacy-preserving task manager. By restricting to a single file with no dependencies, the app can be opened directly from disk in any modern browser, shared as an email attachment, or hosted on any static server — no build step or deployment pipeline required.

### Alternatives Considered

1. **React + Vite SPA**
   - Pros: Component model, hot reload, ecosystem
   - Cons: Requires Node.js, build step, `node_modules`; overkill for a simple task list; breaks the "open from disk" use case

2. **Progressive Web App (PWA) with Service Worker**
   - Pros: Offline support, installable
   - Cons: Multi-file architecture, requires HTTPS for service worker; significantly more complexity for marginal benefit

3. **Cloud-synced SaaS (e.g., Firebase backend)**
   - Pros: Cross-device sync, collaboration
   - Cons: Requires account, backend infrastructure, internet access; contradicts the privacy-first goal

### Rationale

The single-file constraint directly serves the target user (developers and knowledge workers who want zero friction). `localStorage` provides durable persistence without a server. Vanilla JS keeps the implementation readable and auditable without tooling knowledge.

### Consequences

**Positive:**
- Instant startup — no network requests
- Complete data privacy — nothing leaves the browser
- No dependencies to update or audit for vulnerabilities
- Trivially shareable and deployable

**Negative:**
- Data is device/browser-scoped — no cross-device sync
- No collaboration features possible without a backend
- Manual testing only — no unit test framework in scope
- 200-char title limit and localStorage size cap (~5MB) are hard constraints
