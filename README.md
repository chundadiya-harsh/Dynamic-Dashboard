# Dynamic Dashboard & Task Automation Panel

Overview
- Single-page admin dashboard with sidebar, navbar, stats, CSS chart, users table (API), and a Task Automation Panel.
- Features: fetch & display users from JSONPlaceholder, pagination, live search, A–Z / Z–A sorting, add/edit/delete tasks, filters, localStorage persistence, toasts, modal, light/dark themes.

Files
- [index.html](index.html) — now contains the full UI and inlined JavaScript (previously split across `index.js` and `setting.js`)
- [style.css](style.css)

Key implementation points (main symbols)
- Users & API: `fetchUsers`, `renderUserTable`, `renderPagination` — implemented inside script tags in `index.html`
- Tasks: `renderTasks`, `addOrUpdateTask`, `editTask`, `deleteTask`, `toggleTaskComplete` — implemented inside `index.html`
- UI utilities: `showToast`, `showModal`, `escapeHtml` — now in `index.html`
- Settings & theme: `appSettings.loadSettings`, `appSettings.applySettings`, `toggleThemeFromButton`, `updateThemeIcon` — moved into `index.html` and consolidated so initialization happens in one place

How to run
- Open [index.html](index.html) in a browser or serve the folder with a local static server (e.g. VS Code Live Server).
- Because JS is now inlined, edit `index.html` when changing behavior (scripts are at the bottom of the file).
- The app stores tasks and cached users in localStorage (keys: `tasks`, `savedUsers`, `appSettings`). To reset data, clear those keys.

Changes since previous split
- `index.js` and `setting.js` were merged into `index.html`. This simplifies startup ordering and ensures theme/settings initialization runs once (near the end of the HTML file).
- If you previously edited `index.js` / `setting.js`, move edits into `index.html` (search for the matching function names).

Challenges (observed)
- Startup ordering: merging reduced duplicate initialization but keep an eye on script ordering within `index.html`.
- System theme handling: `matchMedia` listener code remains; validate across target browsers.
- Date handling & timezones: deadlines rely on Date parsing; normalize as needed.
- LocalStorage migration: schema changes require careful handling to avoid corrupting user data.
- Accessibility: interactive elements still need ARIA/keyboard improvements.

Suggested quick edits now that JS is inlined
- Move appSettings.loadSettings() to the very top of the main script block to guarantee settings are applied before UI render.
- Add a small date util (in `index.html`) that normalizes deadlines to ISO/UTC before saving.
- Debounce search input inside inlined JS for better UX.
- Add comments in `index.html` near function groups (// Users, // Tasks, // Settings) to ease future edits.

Notes
- State is exposed as `window.state` for cross-section use.
- Settings API is exposed as `window.appSettings` (now defined in `index.html`).

If you want, I can:
- apply the single-entry initialization change in `index.html` (move `appSettings.loadSettings()` earlier),
- add a small date-normalization utility inside `index.html`,
- or generate unit-test scaffolding (requires extracting logic to small testable modules or keeping them in `index.html` and using a test harness). Which would you like next?