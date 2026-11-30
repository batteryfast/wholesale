# Batteryfast Wholesale

Static wholesale product catalogue for Batteryfast. The site is published at `https://batteryfast.github.io/wholesale/` and is built entirely with plain HTML, CSS and locally stored images. No server-side code or build step is required.

## About this site

Batteryfast Wholesale is a B2B-focused catalogue of replacement power-tool batteries, chargers and accessories. Every page is designed to load quickly, read clearly on mobile and desktop, and give Australian buyers the information they need before ordering: exact model compatibility, AUD pricing, local stock status, delivery terms and secure payment details.

All orders are picked and packed from the Granville warehouse in Sydney, NSW 2142. The site highlights `AU Local Australia Post Fast Free Shipping` and uses PayPal checkout with payments received by `sales@batteryfast.org`.

## Quick links

- [Homepage](index.html)
- [All product categories](collections.html)
- [Contact our Sydney warehouse](pages/contact-us.html)

## Repository structure

```text
index.html              Site homepage
collections.html        Full category index
search.html             Simple model search page
collections/            Category pages and nested product pages
products/               Individual product model pages
pages/                  Contact, shipping, FAQ and other information pages
blogs/                  Short buying-guide articles
css/style.css           Shared stylesheet
images/                 Product photos, warehouse photos and trust banners
sitemap.xml             Search-engine sitemap
robots.txt              Crawl instructions
```

## Design and SEO notes

- Each HTML page has a unique title, meta description, canonical URL and Open Graph tags pointing to the GitHub Pages address.
- Product pages carry Product structured data with price, availability and image information.
- Internal links are relative, so the whole folder can be moved or mirrored without rewriting paths.
- The layout uses a compact, hand-written code style with no HTML comments, no framework and no tracking scripts.
- Warehouse photos and trust banners are stored locally under `images/`, so pages do not depend on third-party image hosts.

## Deployment

Upload the contents of this folder to the root of the `batteryfast/wholesale` repository on GitHub. Enable GitHub Pages for that repository and the site will be available at `https://batteryfast.github.io/wholesale/`. Because the site is static, no additional configuration is needed beyond keeping the folder structure intact.
