# Shloka website

The website for **Shloka by TGlobal**, a free daily-verse app for Android, iPhone and iPad. A new verse from the Gita, Vedas, Upanishads, and Jain, Buddhist and Sikh scriptures every hour, as a widget on your phone.

## Pages

| File | What it is |
|---|---|
| `index.html` | Landing page: hero, this hour's verse, features, library, setup steps, FAQ |
| `start.html` | Setup quiz that ads point to (collects leads, then shows store links) |
| `support.html`, `privacy.html`, `terms.html` | Help and legal pages (both app stores need these) |
| `content.json`, `festivals.json` | Verse and festival data, shared with the apps |
| `_headers` / `.htaccess` | Security headers for Netlify/Cloudflare Pages or Apache/cPanel |
| `robots.txt`, `sitemap.xml` | For search engines |

## Run it locally

The pages load their data with `fetch`, so open them through a local server, not by double-clicking the file:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Before going live

- The site address is assumed to be `https://shloka.tglobal.in/` in `index.html`, `robots.txt` and `sitemap.xml`. Change all three if it is hosted elsewhere.
- In `index.html` → `STORES` and `start.html` → `CFG`, paste the App Store and Google Play links once the apps are live. Until then the store buttons say "Coming soon".
- In `start.html` → `CFG.leadWebhook`, set where quiz sign-ups are sent. It is empty now, so sign-ups are not saved anywhere.
- At launch, swap the text store buttons for the official Apple and Google badge artwork.

## Design notes

- All colours, type, spacing, corner shapes and motion are defined once in `tokens.css`, which every page links first. `pages.css` holds the shared pieces (header, buttons, section grounds, long-text pages, footer); each page keeps only its own layout in a short `<style>` block.
- The look is deliberately quiet: stone neutrals, night-indigo text, saffron (the logo colour) only for things you can act on, marigold only as a small accent on dark sections. The temple arch is the one recurring shape. Headings are set in Spectral, reading text in Mukta, scripture in Tiro.
- When you change a stylesheet, bump the `?v=` number on its `<link>` tags so returning visitors don't mix a cached old stylesheet with new pages.
- iPhone visitors see "on your Lock Screen" and an iPhone mockup. Everyone else sees "on your Home Screen" and an Android mockup. This is set by the `data-os` attribute on `<html>`.
- The colours match the apps (Android `Design.kt`, iOS `Content.swift`). If you change the brand colours, change all three.
- "This hour's verse" uses the same rotation code as the apps, so the website and the widgets show the same verse at the same hour.
