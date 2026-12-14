# The Geometry of Cloth

A site about the math, history, and techniques of quilting: block patterns, the 17 wallpaper symmetry groups, and a planner that works out cut sizes and yardage. Live at https://quarterinch.siena.codes.

## Run it

```bash
npm ci
```

```bash
npm start
```

Then open http://localhost:3001. Save a file in `src/` and the open page updates on its own.

Once `npm ci` has run, this works offline, except that the cutters page falls back to system fonts. When `package-lock.json` changes, run `npm ci` again while you're online.

`npm test` runs the tests. `npm run build` writes the site to `dist/`.

## Where things live

- `src/index.html`, `src/index.js`: the main page.
- `src/sections/`: the code for each section of the main page.
- `src/cutters/`: the clay cutters page at `/cutters/`, with its downloadable files in `files/`.
- `src/lib/`: the block and ruler math, which the tests cover.
- `src/styles/`, `src/fonts/`: the styles, and the fonts for the main page.

## Deploys

Pushing to `main` tests, builds, and deploys to GitHub Pages through `.github/workflows/`.
