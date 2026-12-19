# Pick & Share Template - agent guide

Static landing page for **Pick & Share**, an inter-district ride-sharing idea where drivers bid for a rider's trip. Front end only: one HTML page (`dist/index.html`) styled with Tailwind CSS 3. No backend, no database, no tests.

## Stack

- HTML5, Tailwind CSS 3.3 (CLI build), small inline vanilla JS
- Node.js only for the Tailwind CLI (`devDependencies`)

## Hard rules

1. `dist/` is the deployable site. Edit `dist/index.html` directly; it is not generated.
2. `dist/css/app.css` is generated. Never edit it by hand: change `src/app_input.css` or HTML classes, then run `npm run build` and commit the result.
3. Keep paths relative (`./css/app.css`, `./img/...`) so the page opens from the file system and from any sub-folder.
4. No secrets in git. `node_modules/` stays ignored.
5. Code comments and technical docs in English.

## Commands

| Task | Command |
|---|---|
| Install | `npm install` |
| Watch CSS while editing | `npm run dev` |
| Build minified CSS | `npm run build` |
| Preview | open `dist/index.html`, or `npx serve dist` |

## Where things are

- Page: `dist/index.html` (header, search form, Quick Choice, feature cards, footer)
- Tailwind source: `src/app_input.css` (custom rules for `#search_form`, `.search .features`)
- Tailwind config: `tailwind.config.js` (content `./dist/**/*.{html,js}`, no theme extension)
- Images: `dist/img/`

## Docs and workflow

- Map of docs: [docs/index.md](docs/index.md)
- Analysis: [docs/project-analysis.md](docs/project-analysis.md)
- Architecture: [docs/architecture.md](docs/architecture.md)
- Structure: [docs/project-structure.md](docs/project-structure.md)
- Plans: `docs/plans/` (see [index](docs/plans/index.md))
- Tasks: [docs/tasks/index.md](docs/tasks/index.md) (open a task file only from the index)
- Logs: [docs/logs/index.md](docs/logs/index.md) (do not read logs unless the index points you to one)

| Skill | Use when |
|---|---|
| [task-log-manage](skills/task-log-manage/SKILL.md) | Starting, updating or finishing a task, or writing a log |
