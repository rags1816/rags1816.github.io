# Portfolio Hub — How to Change a Status Tag

Quick reference for changing an app's status label (Live / Demo / Beta) on
the `rags1816.github.io` homepage.

## Current status (as of this update)

| App | Tag |
|---|---|
| Category AI | Demo |
| CLM | Demo |
| ProjectCI | Demo |
| Marketing AI | Demo |
| ESG Hub | Demo |
| ESG Diagnostic Toolkit | **Live** |
| CyberScore Pro | Demo |
| Career Toolkit | Demo |
| i-NoCarbon Freemium | **Live** |
| Raaga | Beta |

## How to change one

1. Open the `rags1816.github.io` repo on GitHub.
2. Open `index.html`, click the pencil (edit) icon.
3. Use Ctrl+F / Cmd+F to find the app's `href` line, e.g.:
   ```
   href="https://rags1816.github.io/Cyber/"
   ```
4. A few lines below it, find:
   ```html
   <span class="tag stamp">Demo</span>
   ```
5. Change the word between the tags to `Live`, `Demo`, or `Beta` — nothing
   else needs to change.
6. Commit.

## What each label means (as used on this page)

- **Live** — fully working, ready for someone to actually use, not just
  view as a showcase
- **Demo** — working and deployed, but currently positioned/used mainly as
  a showcase (e.g. shown to prospects, sample data, or a lighter version of
  a bigger product)
- **Beta** — working but still evolving / personal project, not positioned
  as finished or for pitching

Note: an app can genuinely be both "fully working" and "used as a demo" —
if that's the case, use `Live · Demo` instead of picking one:
```html
<span class="tag stamp">Live · Demo</span>
```

## Any downside to "Demo"?

Purely cosmetic — it doesn't restrict access, change hosting, or affect
functionality. The only real trade-off is perception: a viewer might assume
"Demo" means less finished, even if it isn't. Weighed against that, an
accurate label protects you from anyone assuming full production reliability
you're not committing to — consistent with keeping this whole portfolio
honestly labelled rather than oversold.
