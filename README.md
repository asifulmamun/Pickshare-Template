# Pick & Share - Template

Static landing page template for **Pick & Share**, a long-distance (inter-district) car ride-sharing idea: a rider requests a ride between districts, drivers bid with their best offer, and the rider picks the one that fits.

This repository holds only the front end: one HTML page styled with Tailwind CSS. There is no backend, no database and no working search yet.

## About the project

| | |
|---|---|
| Made by | Al Mamun ([asifulmamun](https://github.com/asifulmamun)), team leader |
| Other contributor | SALEHIN10009 (README edit, 2023-08-26) |
| Started | 2023-08-14 (first commit `init`) |
| Last code change | 2023-08-15 (`front page compleged`) |
| Last commit before docs | 2023-08-26 |
| Stack | HTML, Tailwind CSS 3, a few lines of vanilla JavaScript |

## What is on the page

- Header with logo, menu (Home, About, Terms, Privacy, Contact) and a Help button
- Search form: pick-up location, destination, pick-up date and time (date and time default to the current Bangladesh time, UTC+6)
- Quick Choice list of popular routes
- Feature cards (Flexible rentals, No hidden fees)
- Footer with the project description and team leader

## Folder layout

```
dist/          the site itself (open dist/index.html)
  index.html   the only page
  css/app.css  generated Tailwind CSS (committed, do not edit by hand)
  img/         logo and SVG backgrounds
src/
  app_input.css  Tailwind source (edit this, then rebuild)
tailwind.config.js
package.json   npm scripts: dev, build
docs/          analysis, architecture, structure, tasks, plans, logs
skills/        agent skills (task and log management)
AGENTS.md      guide for AI agents; CLAUDE.md links to it
```

Full tree: [docs/project-structure.md](docs/project-structure.md).

## Open and view (no install)

1. Clone the repo:
   ```bash
   git clone https://github.com/asifulmamun/Pickshare-Template.git
   cd Pickshare-Template
   ```
2. Open `dist/index.html` in a browser (double-click it).

Or serve the folder so relative paths behave like a real site:

```bash
npx serve dist
# or
python3 -m http.server 8080 --directory dist
```

Then open http://localhost:8080 (or the address `serve` prints).

## Edit the styles

Needs Node.js 16 or newer.

1. Install the dev dependency (Tailwind CSS):
   ```bash
   npm install
   ```
2. Start the watcher while you edit `dist/index.html` or `src/app_input.css`:
   ```bash
   npm run dev
   ```
   It rebuilds `dist/css/app.css` on every save.
3. Before committing, build the minified CSS:
   ```bash
   npm run build
   ```
4. Commit `dist/css/app.css` together with your HTML or CSS change.

Tailwind scans `dist/**/*.{html,js}` for class names (see `tailwind.config.js`), so new classes only appear after a rebuild.

## Docs

- [docs/index.md](docs/index.md) - map of all docs
- [docs/project-analysis.md](docs/project-analysis.md) - what works, what is missing, known issues
- [docs/architecture.md](docs/architecture.md) - how the page and the CSS build fit together

## License

ISC (from `package.json`).
