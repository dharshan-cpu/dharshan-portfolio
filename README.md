# Dharshan Palanisamy — Portfolio

A single-file, self-contained personal portfolio site for **Dharshan Palanisamy** — AI product developer, frontend builder, and technical analyst based in Tiruppur, India.

Live sections walk through story, skills, work, process, impact, certificates, and contact — framed as seven "worlds" the visitor moves through.

## File

- **`dharshan-portfolio-final.html`** — the entire site: HTML, CSS, JavaScript, the hero photo, project screenshots, certificate images, and the intro voice clip are all embedded in this one file. Nothing else needs to be uploaded alongside it.

## Features

- **Animated star intro** — clicking "Explore" fades out the intro card and a Three.js particle field assembles into "Dharshan Palanisamy" in glowing stars, then dissolves into the site.
- **Voice intro with synced subtitles** — an embedded voice-over plays over the star sequence and continues quietly in the background once the home page reveals itself. Subtitles are timed to the real script.
- **Custom cursor** — a small dot plus a trailing ring that grows on hover over links, buttons, cards, and form fields (desktop/mouse only — disabled on touch devices and for reduced-motion preferences).
- **Selected work** — three shipped projects (Edge, Bachelor Holidays, Niftlib), each with a real screenshot, description, tags, and a live link.
- **Certificates gallery** — four real certificates (AI & Digital Marketing, Generative AI Mastermind, NISM Mutual Fund Distributors, KICE Python Internship) shown as clickable thumbnails that open full-size in a lightbox.
- **Enquiry form → WhatsApp** — the contact form packages the visitor's name, email, subject, and message into a pre-filled WhatsApp message and opens `wa.me` so they just hit send.
- **Quick contact links** — Email (with click-to-copy fallback), WhatsApp, Call, LinkedIn, GitHub.
- **Fully responsive** — single-column mobile layout, with extra tuning so the rotating ring around the hero photo doesn't overflow on small screens.
- **Accessibility basics** — skip-to-content link, `aria-live` captions, reduced-motion fallback that skips the 3D intro and animated cursor entirely.

## Tech stack

Plain HTML/CSS/JavaScript — no build step, no framework, no dependencies to install.

- **Three.js** (loaded from CDN) for the particle name-formation effect
- **Google Fonts**: Fraunces (serif display) and JetBrains Mono (monospace accents), plus Inter for body text
- Native browser APIs: IntersectionObserver (scroll reveals, stat counters), Web Audio-less `<audio>` + Blob URLs (voice clip), Clipboard API (email copy fallback)

## Running it

No server or install required:

1. Download `dharshan-portfolio-final.html`.
2. Double-click to open it in any modern browser (Chrome, Edge, Firefox, Safari).

To host it publicly, upload the single file to any static host (GitHub Pages, Netlify, Vercel, etc.) and point it at `index.html` (rename the file if the host requires that exact name).

> **Note:** if you preview this file inside a sandboxed environment (e.g. a chat tool's live-preview pane), some browser features — audio playback, `mailto:`/`tel:`/`wa.me` links — may be restricted by that sandbox even though they work normally in an actual browser tab. Always do a final check by opening the downloaded file directly.

## Customizing

Everything lives in this one HTML file. Useful places to look:

| What to change | Where |
|---|---|
| Contact number / WhatsApp | Search for `919042387456` — used in the WhatsApp contact link, Call link, and the enquiry form's `wa.me` target |
| Email address | Search for `dharshanpalanisamy145@gmail.com` |
| Subtitles / voice-over timing | The `introCaptions` array (search `introCaptions`) — each entry is `{ at: <seconds>, text: "<line>" }` |
| Intro sequence timing | `runIntroSequence()` and `goHome()` (search `runIntroSequence`) |
| Projects | The `.term-card` blocks inside `<section id="work">` |
| Certificates | The `.cert-card` blocks inside `<section id="certificates">` |
| Colors / fonts | CSS custom properties near the top of the `<style>` block (`--bg`, `--accent`, `--ivory`, etc.) |

## Credits

Designed and built for Dharshan Palanisamy. Certificates and project screenshots belong to their respective issuers/projects and are used here for portfolio display only.
