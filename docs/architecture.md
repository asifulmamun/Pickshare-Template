# Architecture

## Overview

```
src/app_input.css ──┐
                    ├─ Tailwind CLI (npm run dev/build) ──> dist/css/app.css
dist/**/*.html ─────┘   (scans class names)                      │
                                                                  v
                                              dist/index.html <link href="./css/app.css">
```

There is no server side. The browser loads `dist/index.html`, which links one stylesheet and loads images from `dist/img/`. Two inline scripts run on load.

## Page sections (`dist/index.html`)

| Section | Markup | Notes |
|---|---|---|
| Header | `<header>` | Logo `img/logo.png`, text menu, Help button |
| Search | `<section class="search">` | Background `img/search_sectino_bg.svg`; `<form id="search_form">` with `#search_from`, `#search_destination`, `#search_date`, `#search_time`, `#search_submit` |
| Quick Choice | `<section class="grid grid-cols-12">` | Background `img/quick_choice_bg.svg`; popular route links |
| Features | same grid | Flexible rentals, No hidden fees; illustration `img/features_bg_car.svg` |
| Footer | last `<section>` | Project description, team leader link |

## Runtime behaviour

- `#search_date`: script adds 6 hours to the current time and takes the UTC date, giving today's date in Bangladesh (UTC+6) whatever the visitor's time zone; sets it as value and `min`.
- `#search_time`: same offset, sets the current Bangladesh time `HH:MM`.
- Form submit: no handler, `action=""`, so the page reloads with no query parameters (inputs have no `name`).

## Styling

- Tailwind CSS 3.3 with the default theme (`tailwind.config.js` has no extensions or plugins).
- Custom rules in `src/app_input.css`:
  - `.search .features svg` inline-block icons
  - `#search_form input` full width, `py-5 text-lg`
  - Native date/time picker icons moved to the left of the input
- Colours: yellow-300/400 brand background, red-400 search button, gray text.

## Build

| Script | Command | Output |
|---|---|---|
| `dev` | `tailwindcss -i ./src/app_input.css -o ./dist/css/app.css --watch` | unminified, rebuilds on save |
| `build` | same with `--minify` | minified CSS to commit |
