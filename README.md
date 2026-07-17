# The Sacred Garden

A single-page engagement invitation website for Yassen & Shahd, built as one self-contained static HTML file.

## Tech

- Plain HTML5, CSS (custom properties), and vanilla JavaScript — no frameworks, no build step, no external libraries.
- Google Fonts: Cinzel, Cormorant Garamond, Ovo, Amiri.
- Native `<audio>`/`<video>` elements for the background music, opening video sequence, and looping swans video.

## Structure

Everything lives in `index.html`:
- Envelope opening overlay → intro video sequence → main content reveal.
- Hero, verses/prayer, live countdown, location (with embedded Google Map), and RSVP sections.
- A modal RSVP form that submits client-side and shows a thank-you message (structured so it can be wired to a real backend later).

## Running locally

No build or install required. Open `index.html` directly in a browser, or serve it with any static file server:

```bash
npx serve .
```

Then visit the printed local URL.
