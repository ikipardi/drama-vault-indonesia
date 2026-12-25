# Drama Vault Indonesia

A curated directory of official, legal Asian drama platforms and info sites for Indonesian viewers — K-Drama, Chinese drama (dracin), J-Drama, and Thai drama in one place.

**Live site:** https://drama-vault-indonesia.vercel.app/

> The website itself is in Indonesian, written for Indonesian drama fans. This repository documentation is in English.

## What is inside

- Official streaming platforms available to Indonesian viewers, including free/freemium options
- Short-drama and drama info sources: databases, news, and airing schedules
- Filters by category (K-Drama, Dracin, J-Drama, Thai Drama, Database, News, Schedule Info, Indonesian Subtitles) and by access (free to start, paid, info without sign-up)
- Honest stats computed from the data — no pirated streaming, download, or subtitle links

## Tech

- Single static `index.html` (embedded CSS/JS/data), no backend, no database, no API keys
- SEO: canonical URL, Open Graph + Twitter cards, Schema.org JSON-LD (`WebSite`, `WebPage`, `ItemList`, `FAQPage`, `Organization`)
- `robots.txt` and `sitemap.xml` included
- Deployed on Vercel

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Curation rules

- Official/legal sources only. Pirated streaming, download, and subtitle sites are never listed.
- Indonesian subtitle tags are applied only where subtitles are generally available; availability still varies per title.
- Prices are intentionally not listed because platform pricing and promos change often.
- Each entry has an empty `affiliateUrl` field so a verified official affiliate link can be added later without changing the design.

## About

Built for **Info Kdrama** and **Info Dracin**, Indonesian Facebook pages sharing daily drama news, recommendations, and airing info.

- Facebook: https://www.facebook.com/infokdrama.id
- Facebook: https://www.facebook.com/infodracin.id
- WhatsApp Channel: https://whatsapp.com/channel/0029VbE3r0aDp2Q68hBpvc2A

All platform names and trademarks belong to their respective owners. This is an independent directory and is not affiliated with the listed platforms.
