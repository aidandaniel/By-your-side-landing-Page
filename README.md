# By Your Side — Landing Page

A single-focus landing page for **By Your Side (BYS)**, an AI-powered health monitoring system for elderly people living alone in rural areas.

Built following [Unbounce landing page best practices](https://unbounce.com/landing-page-articles/what-is-a-landing-page/): one goal, one CTA, no navigation leaks, mobile-first design.

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Build for Production

```bash
npm run build
npm run preview
```

Output is in the `dist/` folder.

## Deploy

### GitHub Pages

1. Build the site: `npm run build`
2. Deploy the `dist/` folder to GitHub Pages (e.g. via GitHub Actions or pushing `dist/` to a `gh-pages` branch)
3. The Vite config uses `base: "./"` so relative asset paths work on GitHub Pages subpaths

### Netlify / Vercel

- **Build command:** `npm run build`
- **Publish directory:** `dist`

## Customize Contact Info

Replace placeholder contact details in `index.html`:

- Email: `hello@byyourside.com`
- Phone: `(555) 123-4567` / `tel:+15551234567`

Search for these values and update all occurrences (hero, final CTA, footer).

## Project Structure

```
├── index.html          # Single standalone landing page
├── css/styles.css      # Mobile-first styles + brand colors
├── public/assets/hero.svg  # Hero illustration (copied to dist on build)
├── vite.config.js      # Vite config (relative base for GitHub Pages)
└── package.json
```

## Brand Colors

| Token | Value | Usage |
|-------|-------|-------|
| Light blue | `#5BA4E6` | Primary brand, accents |
| Deep red | `#B91C1C` | CTA buttons, urgency |

Defined as CSS custom properties in `css/styles.css`.
