# phoeberanger.com

Static portfolio site. No build step: GitHub Pages serves these files as they are.

## Before you publish
1. Add your résumé as `assets/Phoebe-Ranger-Resume.pdf` (exact name).
2. Replace `[LINKEDIN URL]` in `index.html`.

## Files
- `index.html`: the whole site (HTML, CSS and JavaScript in one file)
- `404.html`: shown for any missing page
- `assets/`: portrait (WebP and JPEG, two sizes), share card, fonts
- `CNAME`: serves the site at phoeberanger.com
- `.nojekyll`: stops GitHub Pages from processing the files
- `robots.txt`, `sitemap.xml`: help search engines find the page

## Live data on the page
- CI badge: GitHub's own status image for `jlf-platform`.
- "Last commit": fetched in the visitor's browser from the public GitHub API (no key; hidden if the call fails).

## Deploy
Settings → Pages → Source: "Deploy from a branch" → `main` / `/ (root)`.
