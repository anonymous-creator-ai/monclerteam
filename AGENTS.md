# AGENTS.md

## Overview
Single-page static redirect/landing page for the "Team Monclar" Roblox community.
There is no framework, no build tooling, and no backend.

## Structure
- `index.html` — the entire app: markup, inline `<style>`, and inline `<script>`.
- `netlify.toml` — static publish config (`publish = "."`, no build command) plus
  security and cache headers.

## Key details
- The redirect destination appears in **three** places inside `index.html`:
  the `REDIRECT_URL` constant in the script, the `#joinBtn` anchor `href`, and the
  `#manual` anchor `href`. Keep all three in sync when changing the target.
- Countdown is 5s (`DURATION` in the script). The progress bar shrinks via a CSS
  `transform: scaleX()` transition driven in JS; the seconds counter uses a 1s
  `setInterval`. Clicking either link clears the timer to avoid a double navigation.
- All visible user-facing copy is in Polish except the English headings/CTA, per the
  original brief. Preserve that mix unless asked otherwise.

## Conventions
- Keep it dependency-free and buildless. Fonts/icons come from CDNs.
- Respect `prefers-reduced-motion` — animations are disabled in that media query.
