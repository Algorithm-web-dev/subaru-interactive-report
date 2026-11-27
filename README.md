# Subaru Pre-Owned Lead Growth 2027 – client presentation

Presentation for Subaru South Africa backing up our findings: GA4 findings on new vs pre-owned leads, the case for redesigning the pre-owned pages, designs for the listing and vehicle pages, a finance calculator and an enquiry impact model.

## Run it

It's a static page: no build step, no dependencies.

- Open `index.html` in a browser, or
- serve the folder, for example `npx serve .` or `python -m http.server`, and open the address it prints.

Fonts (Inter and Space Grotesk) load from Google Fonts, so it needs an internet connection to look exactly right. Everything else is in this folder.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole presentation: markup, styles and scripts |
| `img/today-*.jpg` | Screenshots of the live pages, used on the "Why redesign" slide |
| `img/list-*.jpg` | Current Forester stock photos, used on the listing page design |
| `img/field-*.jpg` | Photos of the 2026 Forester 2.5i Field, used on the vehicle page design |
| `img/subaru-logo.png` | Logo used in the page designs' header |

The images were cropped from screenshots of subaru.co.za, so they're low resolution. Swap in full-size files from the stock feed when you have them, keeping the same file names.

## Using it

- Move between slides with the arrows in the top bar, ← → or PgUp/PgDn. Each slide also has its own link, e.g. `index.html#finance`.
- Interactive: the two page designs (Desktop/Mobile toggle, design notes, branch filter, gallery, finance sliders, questions), the finance calculator slide and the impact model.

## Numbers to keep current

- GA4 figures cover 1 Jan – 12 Nov 2026 (and the same period in 2025).
- Branch stock counts are from 27 November 2026 and change daily.
- The finance defaults (10% deposit, 72 months, 10.75%) and bank fees (R1 207.50 initiation, R69/month) are assumptions to confirm with Subaru’s finance partner.

