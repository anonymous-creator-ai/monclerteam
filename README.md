# Team Monclar — Roblox Community Landing Page

A single-page landing experience that greets visitors and redirects them to the
official **Team Monclar** Roblox community.

**Live redirect target:** https://roblox.com.sy/communities/1950470310/

## What it does

- Shows a branded, Roblox-inspired welcome card ("Join Our Community").
- Automatically redirects to the community after a **5-second countdown** with a
  shrinking progress bar and live seconds counter.
- Offers an immediate **"JOIN OUR COMMUNITY"** button and a manual "kliknij tutaj"
  fallback link for visitors who don't want to wait.

## Tech

- Plain, dependency-free **HTML / CSS / JavaScript** — no build step.
- **Poppins** via Google Fonts and **Font Awesome 6** icons (loaded from CDN).
- Animated blue gradient backdrop, ambient glowing orbs, drifting particles, and a
  glassmorphism card. Fully responsive, with `prefers-reduced-motion` support.

## Run locally

It's a static file — just open it:

```bash
open index.html        # macOS
# or serve it:
npx serve .
```

Or with the Netlify CLI for production-like emulation:

```bash
netlify dev --port 8889
```

## Deploy

Deploys to Netlify out of the box. `netlify.toml` publishes the project root with no
build command, so `index.html` is served directly. Changing the redirect destination
only requires editing the URL in `index.html` (the `REDIRECT_URL` constant in the
inline script and the two anchor `href`s).
