# Interactive CV

Amit Davidi's CV as a single interactive page: a timeline of floating "bubbles", one per
employer or role, each opening a detail dialog. Built with React + Vite.

## Development

```sh
yarn install
yarn dev        # local dev server with hot reload
yarn build      # static production build → dist/
yarn preview    # serve dist/ locally
```

Add `?printable` to the URL (e.g. `http://localhost:5173/?printable`) for a non-interactive
single-pager: every entry is a full-width card with its circle beside the headline, with no
dialogs and no animations.
It's laid out for A4 printing, so the browser's "Save as PDF" gives a clean 3-page CV.

The printable version also shows a direct email and phone, read from a git-ignored `.env`
(copy `.env.example`). Either one that isn't set is left out, so builds without a `.env`
(e.g. the GitHub Pages deploy) carry neither. Note that whatever is set is baked into that build's bundle.

`dist/` is fully static and uses relative paths, so it can be hosted from any path
on any static host.

## Deploy

Live at https://d4vidi.github.io/cv/ (and https://d4vidi.github.io/cv/?printable).
Every push to `main` builds and deploys to GitHub Pages via `.github/workflows/deploy.yml`
(repo Settings → Pages → Source must be set to "GitHub Actions").

To use a custom domain later, add `public/CNAME` containing the domain, point its DNS at
`d4vidi.github.io` (CNAME record, or GitHub's A records for an apex domain), and enable
"Enforce HTTPS" in the Pages settings. No code changes needed.

## Where things live

- `src/data/cv.js` holds all content: profile, timeline entries (bubble labels + dialog
  details), education and skills.
- `src/components/Intro.jsx` holds the intro paragraph (JSX, for the inline highlights).
- `src/components/Timeline.jsx` holds the hand-tuned bubble layout (sizes, offsets, font sizes).
- `src/styles/global.css` holds the visual styles.

The original design export from Claude Design (`Pop.dc.html` + runtime) is in git history
(commit `1eb7d0e`).
