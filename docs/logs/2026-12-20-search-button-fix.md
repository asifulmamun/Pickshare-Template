> Do not read unless the logs index points you here.

# 2026-12-20 Search button fix

## Done
- `dist/index.html`: the search submit input had `type` twice (`type="submit" type="butto"`). Removed the extra `type="butto"`.

## Files changed
- `dist/index.html`
- `docs/project-analysis.md` (moved the issue to Fixed), `docs/logs/index.md`

## Result
- Valid markup; the button still submits the form. No class changes, so `dist/css/app.css` needs no rebuild.

## Open
- The form still has no backend (`action=""`, inputs have no `name`).
