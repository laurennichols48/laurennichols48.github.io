# Lauren Nichols

My personal website at laurennichols.me. I built it with static HTML, CSS, and JavaScript, with no build dependencies.

## Files

`dist/index.html` contains the homepage; `dist/cv.html` contains the CV; `dist/projects.html` contains selected projects. Shared styling is in `dist/style.css`. The assets folder holds the chosen graduation photograph and favicon.

## Publishing

Source lives on `main`. GitHub Pages serves the root of `gh-pages`, generated from `dist`.

After committing changes on main, publish with:

```sh
git push origin main
git subtree push --prefix dist origin gh-pages
```

I manage the domain through Squarespace. Its DNS must point to GitHub Pages. I have left forthcoming social profiles unlinked until I add their URLs.

## Search visibility

Every HTML page includes `<meta name="robots" content="noindex">` to request exclusion from search results. Preserve this tag on new pages. Do not block crawling in robots.txt: search engines need to fetch each page to read the tag. The site remains public to anyone with its URL.

## Interactive project charts

`dist/assets/project-data.js` contains public aggregate results: ML subgroup Brier-score differences transcribed from Table 23 (p. 39) of the synthetic-populations report, and all 14 periods from the growth project’s `results/growth_table_5yr.csv`. `dist/explorers.js` renders the attribute selector, growth measure selector, period slider, and accessible data tables. `dist/explorers.css` supplies responsive chart styles. Charts do not request raw records or run model inference.

The 14.390 explorer uses `assets/survey-data.js`, copied from the corrected WVS aggregate CSV. Country labels follow the WVS Wave 7 v6.0 codebook (pp. 2–3). `survey-explorer.js` displays the pointwise intervals and selected adjusted p-values; intervals are deliberately not changed by the multiple-testing selector. Counts at 5%: unadjusted 26, Bonferroni 13, Holm 13, BH 20.
