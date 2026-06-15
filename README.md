# Countdown Widget

A passive full-screen date countdown widget for the Portal Widgets host. It
follows the `compscirunner/clock-widget` template: one static `index.html`,
configuration through URL parameters, and a `meta-portal-widget.json` manifest.

## Files

- `index.html` - the whole widget, with inline CSS and JavaScript.
- `meta-portal-widget.json` - manifest consumed by the Portal Widgets host.
- `.github/workflows/pages.yml` - deploys the widget to GitHub Pages.

## Local Preview

Open `index.html` directly in a browser, or pass config as query params:

```text
index.html?title=Retirement&subtitle=Days remaining&date=2035-06-01&timezone=America/Boise&accent=%236ee7b7
```

## Publishing

1. Push this folder as a GitHub repo.
2. Enable GitHub Pages through the included workflow.
3. Add the `meta-portal-widget` topic to the repo.
4. Update `homepage` in `meta-portal-widget.json` if the repo URL differs.
