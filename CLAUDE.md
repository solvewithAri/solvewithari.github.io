# solvewithari.github.io

Arijit Paul's full-length technical writing. Plain Jekyll (GitHub Pages' built-in build,
no custom CI), custom minimal layout under `_layouts/` — no theme gem. Styled deliberately
restrained (Karpathy-style): one column, no sidebar, no cards, just a post list and prose.

Full articles live here. `solvewithari.com` (a separate Astro site/repo) carries a short
decision-card landing page per article, linking back to the full piece here or to Medium,
whichever platform a given piece was published on.

## Structure

- `_posts/YYYY-MM-DD-title.md` — one file per post. Front matter: `layout: post`, `title`,
  `date`, `categories`, `tags`.
- `assets/images/` — post images. Reference as `/assets/images/<file>` (no baseurl on this
  site, so absolute paths work directly).
- `_layouts/default.html`, `home.html`, `post.html` — the whole theme. No theme gem; edit
  these directly rather than reaching for a Jekyll theme.
- `assets/css/style.css` — all styling. Plain CSS, no preprocessor.

## Working rules

- Work on a branch, open a PR. A merge to `main` deploys live immediately (GitHub Pages
  builds straight from `main` root, no staging step) — never merge without Arijit's go-ahead.
- No Ruby/Jekyll available to preview locally in some environments — if so, say so rather
  than claiming a build was verified, and lean on correct, conventional Jekyll/kramdown
  syntax (standard front matter, no exotic Liquid) to minimize the risk of a broken build.
- Only use GitHub Pages' whitelisted plugins (jekyll-feed, jekyll-seo-tag, jekyll-sitemap
  already included) — anything else needs a GitHub Actions build instead, which is a bigger
  change; ask first.
- Never invent experiences, numbers, or quotes in a post. Use `[ARIJIT: need detail]`
  instead, same rule as the main site.
