# Resound — ELGC Youth

The standalone site for **Resound**, the youth fellowship of Emmanuel's Living
Gospel Church (ELGC) in Caloocan (ages 13–20, Sundays 3:00 PM).

Dark-neon, single-page, scroll-storytelling site built around Resound's rainbow
brushstroke logo. Astro + GSAP (ScrollTrigger) + Lenis smooth scroll. No React.

Extracted from the main church repo (`elgcv4`) into its own project; the main
site (elgchurch.com) links out to this one.

## Develop

```bash
npm install
npm run dev        # http://localhost:4321
```

## Build & deploy

Static site → Cloudflare Workers (assets-only), bound to **youth.elgchurch.com**.
Deploy is two manual steps (a push alone does NOT update the live site):

```bash
git push origin main
npm run deploy     # = astro build && wrangler deploy
```

The `youth.elgchurch.com` route + DNS are configured in the Cloudflare dashboard
(same `elgchurch.com` zone as the main site).

## Structure

- `src/pages/index.astro` — the whole site (one standalone HTML document with its
  own head, fonts, dark-neon CSS, and the Lenis + GSAP scroll script).
- `src/pages/404.astro` — standalone branded 404.
- `public/RESOUND.png` — hero + nav brushstroke logo (`RESOUND_BLACK.png` is the
  light-background variant).
- `public/gallery/1–14.jpg` — real gallery photos (optimized to ~1400px / ~290KB).
- `public/favicon.svg` — gradient "R" mark.

## Still placeholder / TODO

- `og:image` points at a gallery photo — replace with a purpose-made 1200×630 card.
- Video feature section is a "reel dropping soon" placeholder (swap in `feature.mp4`).
- The horizontal "Vibe" reel is commented out in `index.astro` (masonry gallery
  replaced it); delete or restore as desired.
