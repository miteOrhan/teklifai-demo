# Teklif AI — presentation & browser demo

This public site contains exactly two presentations and one interactive demo.

| Page | What it is |
|---|---|
| `/` (`index.html`) | Turkish presentation, 16 slides |
| `/index-en.html` | English technical presentation, 9 slides (5:00) |
| `/rundemo.html` | Bilingual (TR/EN) static browser demo |
| `/teklif-ai-sunum.pdf` | Turkish deck as PDF |
| `/teklif-ai-technical-en.pdf` | English deck as PDF |

Both decks have a **Demo** button in the bottom-right controls and on the
closing slide. The demo has a TR / EN switch and a `?lang=en` deep link.

## Cost: zero

| Item | Why it is free |
|---|---|
| Hosting | GitHub Pages, public repository, `Deploy from a branch` |
| Actions minutes | Not used — branch deploy uses GitHub's internal Pages build |
| Server / database | None; everything is static HTML |
| AI / API calls | None; demo data is precomputed in `demo-data.js` |
| Fonts / CDN / analytics | None; system fonts and local files only |

Site size: about **3.5 MB**, almost all of it the two PDF decks. GitHub Pages
allows 1 GB per site and a soft limit of 100 GB bandwidth per month.

## Demo

A zero-install browser demo built from a real 5-row extract:

- `excelinput.xlsx` — customer input rows
- `exceloutput.xlsx` — offer output rows

It shows: input rows → Q/H + quantity extraction → source-grounded review →
product / P/N mapping → downloadable samples.

Language behaviour:

- Turkish mode shows the original source text.
- English mode shows an English display translation of each description and
  unit; the original Turkish value stays in `demo-data.js` (`description`,
  `unit`) and is shown when hovering the small `TR` tag.
- Catalog values (product name, P/N) are never translated.

Deep link: `?lang=en` opens the demo in English, `?lang=tr` in Turkish.

> Important: this is a **guided demo with precomputed data**, not the full Java
> parser running in the browser. It is intentionally static so anyone can open
> it without install, account or local file. The full application is a Windows
> desktop app.

## Local preview

Any static server works from the repository root:

```bash
python -m http.server 8080
# presentation: http://localhost:8080/
# english deck: http://localhost:8080/index-en.html
# demo:         http://localhost:8080/rundemo.html
```

Opening the HTML files directly also works; demo data is loaded from a local
JS file, not fetched over HTTP.

## Publishing

1. Push to `main` of this public repository.
2. Settings → Pages → **Deploy from a branch** → `main` / `/ (root)`.
3. The site rebuilds automatically (soft limit: 10 builds per hour).

`.nojekyll` is an empty file that stops GitHub from running Jekyll.

## Related repository

The application source lives in a separate private repository. These two decks
and the 5-row demo extract are the only published artefacts.

## Privacy / data check

The demo uses only 5 selected rows from the original example files, no prices
and no customer identity fields. English descriptions are display translations
added next to the untouched originals. Source files in the application
repository are never modified.
