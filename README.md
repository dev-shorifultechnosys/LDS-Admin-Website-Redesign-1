# LDS Admin — Clean HTML/CSS/JavaScript Website

This package contains a production-ready static bilingual website for LDS Admin.

## Files

- `index.html` — Czech homepage
- `en/index.html` — English homepage
- `privacy.html`, `terms.html` — Czech legal pages
- `en/privacy.html`, `en/terms.html` — English legal pages
- `assets/css/styles.css` — responsive styling
- `assets/js/main.js` — menu, FAQ, form, consent, section animations and dataLayer events
- `assets/img/` — updated LDS Admin logo assets plus retina-ready AVIF/WebP/PNG section images
- `robots.txt`
- `sitemap.xml`
- `404.html`
- `web.config` — IIS configuration
- `DATA_LAYER.md` — GTM/dataLayer event documentation

## Requirement coverage

- Clean static HTML/CSS/JavaScript, no framework
- Czech and English localized pages
- `/` and `/en/` URL strategy
- Login CTAs link to `https://main.ldsadmin.cz`
- Contact form posts JSON to `/api/contact`
- Semantic HTML5 with one H1 per page
- Organization, WebSite, WebPage, SoftwareApplication, BreadcrumbList and FAQPage JSON-LD on homepages
- Canonical, hreflang, Open Graph and Twitter Card metadata
- `sitemap.xml` with language alternates
- `robots.txt` referencing sitemap
- Custom 404 page
- Responsive layout for desktop, tablet and mobile
- Retina-ready images using AVIF/WebP sources with PNG fallback
- Explicit image width/height attributes to reduce CLS
- Lazy loading outside the hero image
- Hero image uses `fetchpriority="high"`
- GTM placeholder with Consent Mode v2 default denied
- dataLayer events for CTA clicks, form submit, language switch, email click, phone click readiness, scroll milestones and consent update
- Public copy cleaned so developer-only delivery notes are not visible on the website
- Client-supplied pylon logo mark adapted into a web-ready LDS Admin SVG wordmark
- Hero/GIS sections use the network map illustration; dispatch and field-work sections use the dispatch illustration
- Legal links are real static pages, not `#` placeholders
- CS/EN language switcher preserves current section through anchor mapping

## Before production

1. Replace `GTM-XXXXXXX` with the real Google Tag Manager container ID in all HTML files.
2. Confirm the final `/api/contact` payload and authentication requirements with the existing API.
3. Review the GDPR/privacy and terms pages with the client or legal owner before public launch.
4. Add a verified phone number only if the client provides one; phone click tracking is already prepared for `tel:` links.
5. Run Rich Results Test, Search Console inspection, PageSpeed Insights and Tag Assistant on the deployed staging URL.
6. Submit `sitemap.xml` in Google Search Console after domain verification.

## Local preview

Open `index.html` directly in a browser or serve the folder through a local static server. When opened from `file://`, the contact form simulates a success state so preview testing does not fail without the API.

## IIS deployment

Upload all files and folders to the website root on IIS. Keep `web.config` in the root. Confirm IIS has URL Rewrite installed if `/en/` rewriting is required.
