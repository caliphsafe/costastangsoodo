# Costa's Tang Soo Do Karate — Redesign

A complete static HTML/CSS/JavaScript website for deployment to Vercel or GitHub Pages. No dependencies, npm install, API keys, or build command needed.

## Deploy to GitHub / Vercel
1. Open the contents of this ZIP and upload **all files and the assets folder** to the root of `caliphsafe/costastangsoodo` (replace `index.html`, `styles.css`, `script.js`, and `README.md`).
2. The original `assets/costas-logo.png` is deliberately preserved in the existing repository and should not be deleted. The current layout uses a typographic brandmark, so the logo file stays available for future placement.
3. On Vercel, import/refresh the GitHub repository. Framework preset: **Other**. Build command: **blank**. Output directory: **blank** (repository root).

## Inquiry setup

The source-of-truth destination is the form `action` attribute in `index.html`:
`https://formsubmit.co/jcostakarate@aol.com`.

The website uses FormSubmit AJAX when JavaScript is available and a standard HTML POST fallback when it is disabled. Every input includes a `name` attribute, so the native fallback can deliver a complete inquiry.

**Activation is a separate step controlled by FormSubmit and the AOL mailbox owner.** Changing the destination email requires confirming the new address with the "Activate Form" link sent by FormSubmit. A test submission is intended to trigger that email. FormSubmit says it retains submissions for up to 30 days while awaiting confirmation. Search the AOL inbox and Spam folders for the activation email, then click its link. If nothing arrives after resubmitting, contact [FormSubmit support](https://formsubmit.co/support); code changes cannot override AOL mail filtering or activate the mailbox on behalf of its owner.

The site's AJAX handler now explicitly detects FormSubmit's activation-required response instead of misleadingly saying an inquiry was delivered. A provider success response is acceptance, **not proof of inbox delivery**. After the mailbox owner activates, test with real inbox access. A phone link is available if email delivery is not ready.

No `config.js`, `mailto`, SMS or separately configured recipient is used.

## Photographs
All 11 uploaded photographs have been embedded as optimized JPEGs in `assets/` and used throughout the hero, Master John Costa feature, programs, banners, and gallery. The Master John Costa profile section now uses `instructor-leadership.jpg`. A photo lightbox supports desktop and mobile.

## Design
Distinctive dojo/editorial direction, with bold condensed typography, angular graphic lines, traditional cream/red/black palette, immersive photography, asymmetrical editorial layout, one-word navigation, large touch targets, accessible mobile navigation, and reduced-motion support. No emoji glyphs used.

## Content verification
Original source: https://costastangsoodo.com/ ; existing repository content as of November 17, 2026. Address: 376 Nash Road, New Bedford, MA 02746. Phone: (508) 979-8111. Master John Costa: 5th Dan per prior site. Confirm exact class times and current availability before advertising specific sessions. The new site avoids inventing class times or testimonials.
