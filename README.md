# Nowa Landing v2.1 — Deploy Guide

A single-file static landing page. No build step. Drop it on any host.

## Fastest way to get a shareable URL (recommended for testing)

1. Go to **https://app.netlify.com/drop**
2. Drag the whole `landing-v2` folder onto the drop zone
3. You'll get a URL like `https://amazing-muffin-abc123.netlify.app` in ~10 seconds
4. Share that URL

No account needed for a temporary URL. Sign up (free) to keep it forever and rename it (e.g., `nowa-preview.netlify.app`).

## Other options

- **Vercel Drop**: https://vercel.com → "New Project" → drag folder
- **Cloudflare Pages**: https://pages.cloudflare.com → upload zip
- **GitHub Pages**: push this folder to a repo, enable Pages in settings

## What's inside

- `index.html` — the full landing page (all CSS and JS embedded)
- `assets/` — images only (total ~530KB)
- `_redirects` — Netlify routing config (safe to ignore on other hosts)

## Things to replace before launch

These are placeholders:
- `assets/hero-family.jpg` — generate from Higgsfield, drop in
- `assets/founder-dan.jpg` — Dan's photo (re-upload and drop in)

## Custom domain later

When you're ready to ship on `nowa.pet` or similar:
- Netlify / Vercel: Settings → Domains → Add custom domain → update DNS
- Costs: $0 for hosting, $10-15/yr for domain
