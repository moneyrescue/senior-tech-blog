# Tech for Grandparents — Site README

A static blog about senior-friendly technology, written for two readers: older adults, and the adult children who help them with tech. Built Nov 30, 2026. Working name "Tech for Grandparents" — rename freely (see "Renaming" below).

## What's in this folder

```
senior-tech-blog/
├── index.html                  Home page with article cards
├── about.html                  About page
├── disclosure.html             Affiliate disclosure (FTC-style, plain language)
├── styles.css                  All styling (senior-friendly: 19px base font,
│                               high contrast, big tap targets, print styles)
├── articles/
│   ├── best-medical-alert-systems.html     Medical Guardian / Bay Alarm / Life Alert / Lively compared
│   ├── set-up-smartphone-for-parent.html   12 settings to change first (iPhone + Android)
│   ├── best-cell-phones-for-seniors.html   Jitterbug Flip2/Smart4, IRIS Easy Flip, Snapfon, TCL, RAZ
│   ├── spot-tech-support-scam.html         Scam red flags + what to do if already scammed
│   └── video-call-grandkids.html           FaceTime / Zoom / Google Meet step-by-step
├── research-notes.md           INTERNAL — sources for every product/price claim
└── README.md                   This file
```

No framework, no build step, no JavaScript. Plain HTML/CSS so it can deploy to GitHub Pages (or any static host) as-is.

## Affiliate links — where they go

**No affiliate programs have been joined yet, so the site currently contains NO live affiliate links.** Every spot where a link should eventually go is marked with an HTML comment in the article source, like:

```html
<!-- AFFILIATE LINK: Medical Guardian — replace this comment with the tracking link after joining their affiliate program (reported $70/sale via ShareASale, 180-day cookie; verify at signup). -->
```

To activate a link: open the article file, find the comment, and wrap the product name (or add a button) with the tracking URL. Keep the disclosure note at the top of each monetized article — it's already in place.

Programs to join (rates from the Nov 30, 2026 niche research — **re-verify at signup**, rates change):

| Program | Reported payout | Where it's mentioned |
|---|---|---|
| Medical Guardian (ShareASale) | ~$70/sale, 180-day cookie | best-medical-alert-systems.html |
| Bay Alarm Medical | ~$65/sale, 365-day cookie | best-medical-alert-systems.html |
| Lively / GreatCall | ~$75/device, 45-day cookie | best-medical-alert-systems.html, best-cell-phones-for-seniors.html |
| Consumer Cellular | via network — check terms | best-cell-phones-for-seniors.html |
| Snapfon | check terms | best-cell-phones-for-seniors.html |
| RAZ Memory Cell Phone | check terms | best-cell-phones-for-seniors.html |
| Life Alert | phone-sales only — tracking number if a program exists | best-medical-alert-systems.html |

Amazon Associates (3–4.5% on electronics) is a reasonable fallback for phones/accessories.

## How to add an article

1. Copy any existing file in `articles/` as a template (they all share the same header/nav/footer).
2. Change the `<title>`, meta description, `<h1>`, and body. Keep the `<h1>` unique per page.
3. Keep the article-meta line ("Updated Month Year") current.
4. If the article recommends products, include the disclosure-note box near the top and mark link spots with `<!-- AFFILIATE LINK: ... -->` comments until programs are joined.
5. Link to 2–3 related articles in the "Keep Reading" box at the bottom, and add the new article to the "Keep Reading" boxes of related older articles.
6. Add a card for it on `index.html` (copy an existing `<li>` in `.article-list`).
7. If you state any price or product claim, add the source + date checked to `research-notes.md`.

Writing rules that keep the brand: plain words, define jargon on first use, numbered steps for anything procedural, real prices including fees, honest weaknesses for every product, no medical advice.

## Renaming the site

The working name appears in: every page's `<title>`, the `.site-title` header, footers, about.html, disclosure.html, and this README. A find-and-replace of "Tech for Grandparents" across the folder handles it.

## Deployment (GitHub Pages)

1. Create a GitHub repo (e.g., `tech-made-simple-for-seniors` or a custom-domain repo).
2. Push the contents of this folder to the repo root (or a `docs/` folder).
3. In repo Settings → Pages, set source to the branch/folder you pushed.
4. Optional: add a custom domain in Settings → Pages (requires a `CNAME` file — GitHub creates it for you) and point DNS at GitHub.

Since all links are relative, the site works from any path (repo subpath or custom domain) without changes.

## Maintenance notes

- **Prices decay.** Medical alert and phone pricing changes often. Re-check prices quarterly and update the "Updated" line + research-notes.md.
- **Design is the brand.** Don't shrink the base font below 18px or reduce contrast — the audience is seniors and their kids. The print stylesheet exists because this audience prints articles.
- **Accessibility:** skip link, focus outlines, semantic headings, and 48px+ tap targets are built in. Keep them when editing.
