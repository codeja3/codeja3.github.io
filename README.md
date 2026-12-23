# Redesigned Portfolio (`codeja3.github.io`)

Zero-build static site positioned for **remote fractional data science, consulting, and technical advisory**.

## Files
- `index.html` — Single-page portfolio featuring hero, impact strip, consulting offerings, industry case studies, 2025–2026 GitHub projects (with 2021 notebooks tucked into an archive section), publications/patents, and contact CTA.
- `styles.css` — Responsive editorial styling with no animation-hiding traps (hero renders immediately).

## Before Deploying
- `resume.pdf` — optionally upload your sanitized PDF resume (no work email) to the repo root, or remove the **Download Resume** button in `index.html` if you prefer resume-by-request via LinkedIn.
- Contact is routed through LinkedIn (`https://www.linkedin.com/in/yiannis-androulakis`) with no public email exposed.

## Deploy to GitHub Pages
Copy `index.html` and `styles.css` into the root of your `codeja3/codeja3.github.io` repository, keeping your existing `*.html` archive notebooks so existing links continue to work:

```bash
git add index.html styles.css
git commit -m "Redesign portfolio for consulting and applied AI advisory"
git push origin main
```
