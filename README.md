# CGMI Davao Landing Page

Single-page website for **Christian Group Ministries Inc. Davao** (CGMI Davao), a Christian church and ministry in Bucana–Ecoland, Davao City, Philippines.

**Live:** https://cgmi-davao.jasperstudio.workers.dev (Cloudflare Workers static assets)

- Source repository: https://github.com/jaszyxt/cgmi-davao-site

- `index.html` — the entire site (HTML + CSS in one file, plus one tiny progressive-enhancement script for the mobile menu; no build step)
- `logo.svg` — the official ministry logo, used in the header brand mark and the footer
- `logo-preview.html` — a quick full-size preview of the logo
- Address: Katunggan St., Bucana–Ecoland, Davao City, Philippines 8000
- Sunday worship: 9:30 AM – 12:00 NN
- Facebook: https://www.facebook.com/cgmidav/

## Design system

| Token | Value | Use |
|---|---|---|
| Canvas | `#FAF6EE` | Page background |
| Ink | `#24382E` | Headings, buttons, dark band |
| Clay | `#9C5435` | Links, accents |
| Gold | `#B98332` | Decorative accent |
| Tint | `#F1E9DA` | Alternate sections |
| Headings | System serif (Palatino/Georgia stack) | Section titles |
| Body | System sans (system-ui) | Copy |

No web fonts are used, so the page stays under ~35 KB and loads fast on mobile data.

## How to edit

1. Open `index.html` in any text editor.
2. Text meant for editing is between `<!-- EDIT -->` and `<!-- /EDIT -->` markers, or is plain copy inside `<p>`/`<h3>` tags.
3. Keep the same structure (don't delete closing tags) and save.
4. Open the file in a browser to preview. No server needed.

## Deploy (free option)

1. Create a GitHub repository with `index.html` and this README.
2. Connect it to Cloudflare Pages (or Netlify) as a static site, build command empty, output directory `/`.
3. The site deploys with HTTPS automatically. Add the custom domain when one is purchased.

Alternative: drag the folder into Netlify Drop.

## Before launch (TODO)

- [ ] Confirm the prayer-request inbox owner (currently all requests go through Messenger)
- [ ] Decide the domain name (suggested: `cgmidavao.org`; check availability)
- [ ] Verify the Messenger link `m.me/cgmidav` resolves
- [ ] Add official giving channels (GCash/Maya/bank) only when the ministry confirms them
- [ ] Add a phone number and email only if the ministry wants them public
- [ ] Take real photos of the congregation (with consent) and replace the text-only design accents
- [ ] Claim a Google Business Profile, then add it to `sameAs` in the JSON-LD
- [ ] After the domain is chosen: add `<link rel="canonical">`, `og:url`, and JSON-LD `url` + `@id` (all the same URL)

## Notes

- No analytics and no cookies are used by default, so the privacy line in the footer is accurate. If analytics are added later, update that line.
- Lat/long in the structured data (7.0478059, 125.6020975) came from the ministry's Facebook map link; verify against Google Maps.
- The page has no contact form on purpose: there is no verified inbox or form endpoint yet. Messenger is the contact channel.
