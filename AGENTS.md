# AGENTS.md

Static single-page portfolio (no package manager, build step, or tests).

## Files
- `index.html` — all page content and structure.
- `style.css` — all styling; linked directly from `index.html`.
- `assets/js/main.js` — trivial script (only `console.log`).
- `assets/imgs/`, `assets/cv/` — local images and CV PDF.

## Preview
Open `index.html` directly or serve locally:
```sh
python3 -m http.server
```

## Conventions / gotchas
- Page content is Portuguese (`lang="pt-br"`); keep new copy in Portuguese.
- Use relative paths without a leading slash (`assets/...`), so the site works when hosted under a subpath.
- CSS uses plain selectors keyed on exact existing IDs/classes (`#hero`, `#project-entries`, `#experiencia`, `.project-card`, `.xp-entry`, etc.), `clamp()` fluid sizing, and breakpoints at `1200px`, `900px`, `600px`. Match this style; do not introduce frameworks or a build pipeline.
- Sticky header height is set by `--altura-header` (76px) and shared with `scroll-margin-top` on anchored sections — change the variable, not both values separately.
- The design does not use a global CSS `zoom`; sizes are tuned for 100% browser zoom.
- Project cards use CSS typographic covers (`.project-cover`) instead of images; real screenshots can replace the cover block later.
- External CDN assets (Google Fonts, Tabler Icons) are loaded from `index.html`/`style.css`; no local vendoring.
