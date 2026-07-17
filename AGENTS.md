# AGENTS.md

## Project

Single-page engagement invitation site ("The Sacred Garden") for Yassen & Shahd. The entire application is one static file: `index.html`. There is no build system, no package.json, and no server-side code.

## Architecture

- All CSS lives in a single `<style>` block; all colors are defined as CSS custom properties in `:root` (`--cream`, `--gold`, `--gold-light`, `--brown`, `--brown-soft`, `--wine`).
- All JavaScript lives in a single `<script>` block at the end of the file, split into four IIFEs, each handling one concern:
  1. Intro sequence (envelope tap → intro video → reveal floating audio button)
  2. Countdown timer (target date computed against `new Date('August 5, 2026 19:00:00')`)
  3. Scroll reveal via `IntersectionObserver` (`.reveal` / `.reveal.in` classes, fires once per element)
  4. RSVP modal + form (client-side only submit, no backend wired up)
- Media (audio, video, images) is loaded from fixed external CDN URLs (R2 buckets and Tilda CDN) — these URLs are exact and should not be modified without updating the design spec they came from.

## Conventions

- Keep the site as a single HTML file unless the scope changes significantly (e.g. adding a real backend for RSVP submissions). If a backend is added later, the RSVP form's `submit` handler in JS Block 4 is the integration point — it already builds a `formData` object ready to be POSTed.
- Section-by-section comments (`/* ================ SECTION ================ */`) mark boundaries in both CSS and JS — preserve this pattern when editing.
- Responsive breakpoint is `max-width: 600px`, matching the original spec's mobile scaling rules for names, verse text, section titles, and countdown numbers.

## Non-obvious decisions

- The RSVP form intentionally does not call any API — it flips two `display` states (form → thank-you message) client-side, per the original request that no backend was specified.
- The wax seal image and decorative accent images (flowers, ornaments, dividers) are placed using best design judgment since their exact pixel placement could not be verified against a live reference; they are not meant to be treated as pixel-perfect specs.
