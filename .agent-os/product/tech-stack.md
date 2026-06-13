# Technical Stack

- **Application Framework:** Vanilla HTML5 / ES2020+ JavaScript (no framework)
- **Authentication:** None — client-only, no user accounts
- **Database:** Browser `localStorage` (key: `"todo-app-tasks"`)
- **ORM:** None — plain JSON serialization via `JSON.stringify` / `JSON.parse`
- **API Pattern:** None — all logic is client-side
- **Application Hosting:** Any static file host (open directly from disk, or `npx serve .`)
- **Deployment:** Copy `index.html` to any web server or share as a file
- **Code Repository:** TBD
- **Testing Framework:** None — manual browser validation against spec
