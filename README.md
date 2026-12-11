# phoeberanger.com

My portfolio site. One HTML file, no framework, no build step, hosted on GitHub Pages.

**Live:** [phoeberanger.com](https://phoeberanger.com)

## Why it is built this way

I am a data engineer, so I treated this page like a small production system: fast, testable, honest about its data and cheap to run.

| Decision | Reason |
|---|---|
| Plain HTML, CSS and JavaScript | Nothing to build, nothing to upgrade, nothing to break. The site loads in one request plus assets. |
| Fonts and images served from this repo | No third-party font requests, and the page renders the same everywhere. |
| WebP images in two sizes | Phones download the small one. The hero image is about 70% smaller than the original. |
| Live signals that hide themselves | The page reads the GitHub API for my main project. "Last commit" appears only if it is under 30 days old; "CI passing" appears only if the last run passed. If the API fails, nothing breaks. |
| A scoring model visitors can use | The sliders run the same formula as `fct_monthly_scores.sql` in [jlf-platform](https://github.com/phoeberanger/jlf-platform). A reader sees the business logic instead of reading about it. |
| Cookie-free analytics | [GoatCounter](https://www.goatcounter.com) counts visits and a few named clicks (résumé, project links, contact). No cookies, no personal data. |

## Features

- Light and dark mode: follows the system setting, with a toggle that remembers the choice
- Scroll reveals, count-up numbers and hover states, all switched off for visitors who ask for reduced motion
- Keyboard support: skip link, visible focus outlines, real buttons and links
- Link previews: Open Graph card and schema.org data for LinkedIn, Slack and search engines
- A custom 404 page and a clean print layout

## Structure

```
index.html        the whole site: HTML, CSS and JavaScript
404.html          shown for any missing page
assets/           portrait (WebP + JPEG), share card, fonts, résumé
CNAME             custom domain for GitHub Pages
.nojekyll         serve the files as they are
robots.txt        crawler rules
sitemap.xml       one-page sitemap
```

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. A local server is needed for the live GitHub data; the rest also works if you open `index.html` directly.

## Deploy

Every push to `main` is live within a minute. GitHub Pages serves the repository root.

## Licence

Code: MIT. Text, portrait and résumé: © 2026 Phoebe Ranger, all rights reserved.
