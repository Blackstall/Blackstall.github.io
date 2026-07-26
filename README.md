# blackstall.github.io

Personal landing page for **Farris Nasarudin** — Risk &amp; Fraud Analyst (Corporate Banking),
Kuala Lumpur. Built to be read by recruiters in under two minutes.

Live at **https://blackstall.github.io**

## Structure

```
index.html          the entire site (inline CSS + ~20 lines of JS)
assets/farris.jpg   headshot, 900×1125, 80 KB
README.md           this file
```

No build step, no dependencies, no external requests. One file renders the whole page.

## Do not add a CV PDF to this repo

The "Full CV on LinkedIn" buttons point at
`linkedin.com/in/farrisnasarudin` deliberately. **Every CV variant in
`Desktop\Business\SAP\Resume\` contains the phone number `+60 17-497 8188`**, and GitHub Pages
serves every file in the repo — an unlinked PDF is still fetchable at a guessable URL, so
simply removing the link would not have been enough.

If a downloadable CV is wanted later, redact the phone number **first**, then add the file and
repoint the buttons.

## Content decisions

The resume folder holds several role-tailored CVs that **disagree on facts, not just
emphasis**. `Farris Nasarudin KYC.pdf` is authoritative for this page:

| | KYC CV (used) | Corporate Finance CV (superseded) |
|---|---|---|
| Job title | Senior Case Management Officer — Corporate Fraud | Risk & Fraud Analyst — Corporate Banking |
| Volume reviewed | RM440M+ | RM300M+ |

Positioning is **financial crime**, not corporate finance. Hero, meta tags, marquee,
specialisation cards, About copy, timeline and contact blurb all follow from that.

SAP FICO, AWS, Oracle and Mandarin appear on the page although the KYC CV omits them — they
are genuine credentials from the other CV variants.

## Editing

Sections are marked with comment banners (`<!-- ==================== TOOLS ==================== -->`).

Theme colours are CSS custom properties in the `:root` block at the top of `<style>`.
The design is committed to dark; a `@media (prefers-color-scheme: light)` block keeps it
legible for users who force light mode. Change a colour in both places.

Proficiency bars read their target width from a `data-w` attribute and animate on scroll:

```html
<span class="pct">85%</span>
...
<div class="bar"><i data-w="85"></i></div>
```

Update **both** numbers — the badge text and `data-w` — or they will disagree.

The values are deliberately anchored to the CV's own wording rather than set high across the
board: "Advanced Excel" → 95%, "Python (Basic)" → 45%, "SAP FICO in progress" → 60%. The page
links to a LinkedIn profile carrying those same qualifiers, so inflating the bars would put
the page in direct contradiction with the profile a recruiter opens next.

## Icons

Brand marks are inlined as SVG paths (no CDN, no network request). Path data comes from
[Simple Icons](https://simpleicons.org), which releases its icon data under CC0. The logos
themselves remain trademarks of their respective owners and are used here only to identify
the software — standard nominative use for a skills listing.

Two marks are generic rather than vendor logos, deliberately:

- **SQL** uses a database cylinder, because SQL is a language and not a product. Using the
  MySQL dolphin or the Microsoft SQL Server mark would claim a specific vendor.
- **Excel VBA** uses a code glyph in Excel green, so it doesn't duplicate the Excel tile
  directly above it.

Each icon's colour is set inline via `style="color:#..."` and the SVG inherits it through
`fill:currentColor`. Colours are the official brand hex, brightened where the true value was
too dark to read on a near-black card (Excel `#217346` → `#21A366`, Python `#3776AB` →
`#4B8BBE`, Power Automate `#0066FF` → `#2F80FF`).

## Deploying

GitHub Pages serves `main` at the repo root:

```bash
git add -A
git commit -m "update portfolio"
git push
```

Live in about a minute.

## Local preview

```bash
start index.html      # Windows — no server needed
```
