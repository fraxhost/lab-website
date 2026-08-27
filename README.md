# Software Security Research Lab — Website

Static site for the Software Security Research Lab, Department of Computer Science, University of Alabama.

## Pages

- `index.html` — home
- `people.html` — PI and graduate researchers
- `publications.html` — full publication list
- `research.html` — research themes
- `news.html` — announcements
- `join.html` — how to apply

## Structure

- `styles.css` — the design system (tokens + components: buttons, tags, nav, tables)
- `assets/` — headshots (`rahman.png`, `ryan.png`, `erfan.png`)

No build step, no dependencies — plain HTML/CSS.

## Local preview

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Notes

- `assets/rahman.png`, `assets/ryan.png`, and `assets/erfan.png` are placeholder monochrome initials. Replace them with real headshots (same filenames, roughly square) whenever available.
- Deployment (GitHub Pages, Cloudflare Pages, etc.) is handled outside this repo — push to your remote of choice and enable static hosting.
