# TypeScale

A typographic scale generator with Japanese font support, font pairing, and multi-format export (CSS, Tailwind, SCSS). Works fully offline once installed.

## Deploy

**Vercel** (recommended)
```bash
npm i -g vercel
vercel --prod
```

**Netlify**
Drag the `typescale/` folder into [app.netlify.com/drop](https://app.netlify.com/drop), or use the CLI:
```bash
npm i -g netlify-cli
netlify deploy --prod --dir .
```

**GitHub Pages**
Push this folder to a repo, enable Pages → Deploy from branch → `main` / `(root)`.

---

## Install on Phone

### iOS (Safari)
1. Open the deployed URL in Safari
2. Tap the **Share** button (bottom toolbar)
3. Scroll down → tap **Add to Home Screen**
4. Tap **Add** — the app icon appears on your home screen

### Android (Chrome)
1. Open the deployed URL in Chrome
2. Tap the **⋮** menu → **Add to Home screen**
3. Or wait for the install banner to appear automatically
4. Tap **Install**

The app opens in standalone mode (no browser chrome) and works offline after the first load.
