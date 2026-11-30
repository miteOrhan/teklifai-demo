# Teklif AI — Browser Demo

## Cost: zero

This demo is designed to cost **nothing**:

| Item | Why it is free |
|---|---|
| Hosting | GitHub Pages, **public repository**, `Deploy from a branch` |
| Actions minutes | Not used — branch deploy uses GitHub's internal Pages build |
| Server / database | None; it is a static HTML file |
| AI / API calls | None; data is precomputed and stored in `demo-data.js` |
| Fonts / CDN / analytics | None; system fonts and local files only |

Site size: about **40 KB**. GitHub Pages allows 1 GB per site and a soft limit
of 100 GB bandwidth per month, so this is far below every limit.

### The two rules that keep it free

1. **The publishing repository must be public.**
   On the GitHub Free plan, Pages works only for public repositories. Private
   repositories need a paid plan (Pro/Team), so they are **not** zero cost.
2. **Publish only the `demo/` folder.**
   This project's `data/` folder alone is about 1.5 GB, which is above the 1 GB
   Pages site limit. Publishing the whole `teklifai` repository from its root
   would fail or be trimmed, and would expose internal data.

That is why the recommended setup is a **separate small public repository**
that contains only these files (Option A below).

## What this is

A **zero-install, static browser demo** built from a real 5-row extract of:

- `data/examples/girdi1ornek.XLSX` (published as `excelinput.xlsx`)
- `data/examples/çıktı1ornek.xlsx` (published as `exceloutput.xlsx`)

The published demo uses neutral English file names so the download links are
easy to recognise. The originals are never renamed or modified; only the small
demo copies carry the `excelinput` / `exceloutput` names.

It shows the product flow in Turkish and English:

1. Customer input rows
2. Q/H + quantity extraction
3. Source-grounded review
4. Product / P/N mapping
5. Downloadable input and output samples

Language behaviour:

- Turkish mode shows the original source text.
- English mode shows an English display translation of each description and
  unit; the original Turkish value stays in `demo-data.js` (`description`,
  `unit`) and is shown on hovering the small `TR` tag.
- Catalog values (product name, P/N) are never translated.

Deep link: `?lang=en` opens the demo in English, `?lang=tr` in Turkish.

No backend, database, account, API key or local file is required.

> Important: this is a **guided demo with precomputed data**, not the full Java
> parser running in the browser. It is intentionally static so anyone can open
> it from GitHub Pages. The full application is the Windows desktop app.

## Files to publish

```text
index.html            # tiny redirect to rundemo.html (keeps the root URL working)
rundemo.html          # the demo page
demo-data.js
assets/excelinput.xlsx
assets/exceloutput.xlsx
.nojekyll
```

`.nojekyll` is an empty file that stops GitHub from running Jekyll on the site.

## Option A — separate public demo repository (free, recommended)

Keeps the application source and the 1.5 GB data folder private.

1. Create a new **public** repository, for example `teklifai-demo`.
2. Copy the files listed above to its root.
3. Repository **Settings → Pages**.
4. Source: **Deploy from a branch** → branch `main`, folder `/ (root)`.
5. Demo URL:
   - `https://<owner>.github.io/teklifai-demo/rundemo.html`
   - or the short form `https://<owner>.github.io/teklifai-demo/` (redirects)

The new repository's default branch may be `main` or `master`; pick whichever
one exists. No build step, no workflow run, no Actions minutes. Pushes to that
branch republish automatically (soft limit: 10 builds per hour).

## Option B — `gh-pages` branch in a public repository

Same cost profile as Option A, useful if you want the demo versioned next to
the code but still published from a separate branch:

```
git subtree push --prefix demo origin gh-pages
```

Then Settings → Pages → `gh-pages` / `/ (root)`. Only the `demo/` contents are
published, so the 1.5 GB `data/` folder never reaches Pages.

This still requires the repository itself to be **public**, because Pages on
the Free plan does not work for private repositories. If `teklifai` must stay
private, use Option A instead.

## Local preview

Any static server works:

```bash
cd demo
python -m http.server 8080
# open http://localhost:8080/rundemo.html
```

Opening `rundemo.html` directly also works because data is loaded from a local
JS file, not fetched over HTTP. `index.html` only redirects to it.

## Privacy / data check

The demo uses only 5 selected rows from the example pair, no prices and no
customer identity fields. English descriptions are display translations added
next to the untouched originals. Before making the demo repository public,
confirm that these example rows may be published. If not, replace
`demo-data.js` and the two demo workbooks with synthetic equivalents; the page
does not depend on the original filenames.
