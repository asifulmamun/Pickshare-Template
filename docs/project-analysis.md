# Project analysis

Analysed 2026-12-19 on `main` at `43f8256`.

## What it is

A static landing page template for **Pick & Share**, a long-distance car ride-sharing concept for Bangladesh: riders request inter-district trips and drivers bid. Built in August 2023 by Al Mamun (team leader) as the front page of a planned product. Only the home page exists.

## History

| Date | Commit | Author | Change |
|---|---|---|---|
| 2023-08-14 | `cf44ede` | asifulmamun | init |
| 2023-08-14 | `402b67f`, `c33dab5`, `f67ff36` | Al Mamun (from other PCs and git identities) | test commits |
| 2023-08-14 | `138aeb7` | asifulmamun | Tailwind init |
| 2023-08-14 | `54eec2a` | asifulmamun | CSS added |
| 2023-08-15 | `dda6fe7` | asifulmamun | front page completed |
| 2023-08-26 | `43f8256` | SALEHIN10009 | one line added to README |

Single branch: `main`.

## What works

- Responsive-ish header, hero search form, Quick Choice routes, two feature cards, footer.
- Date input defaults to today in Bangladesh time and blocks past dates; time input defaults to the current Bangladesh time.
- Tailwind build via `npm run dev` / `npm run build`.

## What is missing

- No backend: the search form has `action=""` and submits to the same page.
- Menu links (Home, About, Terms, Privacy, Contact) and the Help button go nowhere.
- Quick Choice route links all point to `./`.
- No `<title>`, meta description or favicon in `<head>`.
- No other pages, no JS bundle, no tests, no deployment config.

## Known issues

- Submit input has `type` twice (`type="submit" type="butto"`); the browser uses the first, so it works, but the markup is invalid.
- The search form uses `grid-cols-5` with no mobile breakpoint, so it is cramped on phones.
- `placeholder:gray-100` is not a valid Tailwind class and has no effect.
- `src/app_input.css` uses `width: fill-available`, which needs vendor prefixes (`-webkit-fill-available`) in most browsers.
- `package.json` repository and homepage URLs use the old name `Pick-and-Share-Template`; GitHub redirects them.
- File name typo `search_sectino_bg.svg` (used consistently, so it works).

## Secrets check

No API keys, tokens or passwords found in tracked files.
