# Kiln Kissed Ceramics Website

This repository contains the public website for **Kiln Kissed Ceramics by Bhavya Kothari** — a small-batch, handmade ceramics studio based in Sunnyvale, CA.

The site is now a **light Jekyll site** deployed with **GitHub Pages**. Jekyll is used to keep shared layout pieces, metadata, navigation, schema, events, and page-specific scripts/includes easier to maintain while still keeping the site simple and static.

Live site:  
https://www.kilnkissedceramics.com

---

## What's in this repo

This repo only contains the **public-facing website files**. There is **no private customer data, no orders, and no internal tooling** stored here.

Typical structure:

- `_config.yml` – Jekyll configuration, including the Events collection
- `_layouts/default.html` – Shared HTML shell for pages
- `_includes/` – Shared and page-specific includes for head metadata, GTM, header, footer, styles, schema, navigation script, and lightboxes
- `_data/` – YAML data used by Jekyll-rendered pages, including Contact form configuration
- `_event_data/` – One markdown file per event; used to render the Events page and Event schema
- `index.html` – Home page
- `gallery.html` – Photo gallery of recent work with a lightbox viewer
- `shop.html` – Information on how to shop online/in person
- `about.html` – About Bhavya and the Kiln Kissed Ceramics story
- `contact.html` – Contact form and social links
- `thankyou.html` – Simple thank-you page after form submission
- `events/index.html` – Public Events page, available at `/events/`
- `pop-ups/workplace/index.html` – Direct-link landing page for Bay Area workplace pop-ups, available at `/pop-ups/workplace/`
- `events/YYYY/event-slug/` – Event image folders
- `style.css` – Shared site-wide styles
- `robots.txt` – Basic crawler instructions
- `sitemap.xml` – Sitemap for search engines, kept in sync with live pages
- `sitemap.txt` – Plain-text list of the same public page URLs
- `assets/` – Images and other static assets

---

## Jekyll structure

The site uses a small Jekyll setup rather than a heavy theme or framework.

Shared layout and includes:

- `_layouts/default.html` owns the shared page shell:
  - `<!doctype html>` / `<html>` / `<head>` / `<body>`
  - GTM includes
  - shared head metadata
  - header and footer
  - main content wrapper
  - shared navigation script
  - conditional page-specific schema, styles, and lightboxes
- `_includes/head.html` renders shared metadata, favicons, canonical links, Open Graph, Twitter metadata, and the shared stylesheet.
- `_includes/header.html` and `_includes/footer.html` render the shared site chrome.
- `_includes/nav-script.html` handles the mobile navigation drawer.
- `_includes/buy-in-person.html` renders the shared "Buy in Person" card used
  by both the Home and Shop pages. Edit this include rather than duplicating or
  changing the section separately on either page.
- `_includes/event-card.html` and `_includes/event-lightbox.html` render the
  event card and details viewer shared by the Home and Events pages.
- Page-specific includes are used where helpful, such as:
  - `_includes/styles-home.html`
  - `_includes/styles-about.html`
  - `_includes/styles-shop.html`
  - `_includes/styles-events.html`
  - `_includes/styles-gallery.html`
  - `_includes/styles-contact.html`
  - `_includes/styles-workplace-popups.html`
  - `_includes/styles-event-components.html`
  - `_includes/lightbox-gallery.html`
  - `_includes/script-home-events-carousel.html`
  - `_includes/schema-localbusiness.html`
  - `_includes/schema-events.html`
  - `_includes/schema-gallery.html`

Home uses `schema: home` to load both the LocalBusiness and Events schema
includes; there is no separate Home schema include.

Pages use Jekyll front matter to opt into page-specific behavior. Example:

```yaml
---
layout: default
title: Gallery | Kiln Kissed Ceramics Pottery Portfolio
description: Browse the Kiln Kissed Ceramics gallery for a visual overview of vibrant glazes, rich textures, and organic details that give each piece its own unique character.
canonical_url: https://www.kilnkissedceramics.com/gallery.html
schema: gallery
page_styles: gallery
lightbox: gallery
---
```

---

## Workplace pop-ups and Contact form

The site includes a direct-link landing page for workplace pop-ups:

```text
/pop-ups/workplace/
```

This page is intentionally **not** in the main navigation or footer. It is
linked from the shared "Buy in Person" section on both the Home and Shop pages
and can also be shared directly.

The workplace page CTA buttons link to the Contact form with a query parameter and anchor:

```text
/contact.html?inquiry=workplace_popup#workplace-inquiry
```

That URL scrolls to the workplace inquiry card and pre-selects the "Workplace pop-up / employee market" inquiry type.

The Contact form is configured through:

```text
_data/contact_form.yml
```

Important Contact form behavior:

- The existing Formspree endpoint is reused; there is no separate workplace form.
- Common fields are always shown.
- Inquiry-specific field groups are controlled by lightweight JavaScript in `contact.html`.
- Inactive field groups are hidden and disabled so irrelevant fields do not submit to Formspree.
- Required markers are rendered from the YAML `required` flags.
- Stable `name` values and inquiry `value` values should not be changed casually because they affect Formspree submission keys and conditional behavior.

---

## Events system

The Events page is built with Jekyll data files stored as a collection in `_event_data/`.

Each event has one markdown file, for example:

```text
_event_data/2026-05-30-sjmade-fest.md
```

The public Events page is:

```text
events/index.html
```

which is available at:

```text
/events/
```

Important behavior:

- The main event-card list on the Events page shows active events only; past
  events appear in the collapsible archive below it.
- Recent events use `status_buffer_days: 1`, so their archive cutoff is midnight
  at the start of the day after the end date, in the build's timezone. The
  calculation uses the end date rather than the event's closing time.
- Event status is calculated during the Jekyll build. Trigger a manual rebuild
  after the cutoff to move the event into the compact, collapsible Past archive
  and remove it from the Home carousel.
- Older event records still use `status_buffer_days: 2`; the template fallback
  is also 2 when that setting is omitted.
- The archive groups past events by year, shows a dynamic count for each year,
  expands the current year by default, and keeps older years collapsed.
- If the current year has no past events, the newest available year expands
  instead.
- Archived event details open in the existing event lightbox.
- Section links near the top of the Events page show dynamic upcoming and past
  event counts.
- Links to `/events/#past-events` automatically expand the archive; the Home
  and Shop "Buy in Person" sections use this deep link.
- Event details open in a lightbox.
- The Events page lightbox can navigate through all events, including past
  events. The Home page lightbox contains active events only.
- Event schema is generated from `_event_data/` through `_includes/schema-events.html`.
- Events use `dataLayer.push()` analytics events only; GA4 is handled through GTM.

The Home page uses the same event data and active-event calculation in a
manual carousel:

- The existing pottery banner is the first slide.
- Each active event appears as a complete event-card slide on desktop. Mobile
  uses a compact card that omits the address; "View details" opens the complete
  event information.
- The carousel has side Previous/Next controls on desktop, below-carousel
  controls on mobile, slide dots, keyboard navigation, and mobile swipe
  navigation; it does not advance automatically.
- Event cards and the details lightbox are shared with the Events page.
- When no events are active, the original pottery banner appears without
  carousel controls.

Event images are organized under event-specific folders, for example:

```text
events/2026/sjmade-fest/sjmade-fest-2026.webp
events/2026/ovcag-spring-sale/ovcag-spring-sale-2026.jpg
```

---

## Gallery lightbox behavior

The Gallery page uses `_includes/lightbox-gallery.html` and `_includes/styles-gallery.html`.

The lightbox supports:

- Click-to-open larger image view
- Next/Previous buttons
- Looping navigation
- Keyboard support:
  - `Esc` closes the lightbox
  - Left / Right arrow keys move between images
- `dataLayer.push()` analytics events:
  - `gallery_lightbox_open`
  - `gallery_lightbox_navigate`
  - `gallery_lightbox_close`

Gallery ImageObject structured data is kept in `_includes/schema-gallery.html`.

---

## Analytics & Tag Management

The site uses **Google Tag Manager (GTM)** to send data to **Google Analytics 4 (GA4)**.

High-level setup:

- GTM is loaded through shared Jekyll includes:
  - `_includes/gtm-head.html`
  - `_includes/gtm-body.html`
- GTM is included by `_layouts/default.html`, so it loads consistently across pages that use the shared layout.
- Do **not** add direct GA4 / `gtag.js` snippets to individual pages.
- Page interactions should use `dataLayer.push()`.
- GTM handles mapping those `dataLayer` events to GA4.

Current lightbox/event interaction examples include:

- `gallery_lightbox_open`
- `gallery_lightbox_navigate`
- `gallery_lightbox_close`
- `event_lightbox_open`
- `event_lightbox_navigate`
- `event_lightbox_close`
- `event_external_click`
- `home_event_carousel_navigate`

All analytics configuration, tags, triggers, and variables live in GTM, **not** in this repo.

---

## Running the site locally

This site should be previewed with Jekyll, not a plain static file server.

Ruby is managed with `rbenv`. The repo uses a repo-local Ruby version file:

```text
.ruby-version
```

Expected Ruby version:

```text
3.1.6
```

For first-time setup, activate Ruby 3.1.6 with `rbenv`, then install the locked
Bundler version and dependencies from the repo root:

```bash
gem install bundler -v 2.6.9
bundle install
```

To preview the site:

```bash
bundle exec jekyll serve
```

Then open:

```text
http://localhost:4000/
```

Useful local URLs:

```text
http://localhost:4000/
http://localhost:4000/gallery.html
http://localhost:4000/shop.html
http://localhost:4000/about.html
http://localhost:4000/contact.html
http://localhost:4000/events/
http://localhost:4000/pop-ups/workplace/
http://localhost:4000/contact.html?inquiry=workplace_popup#workplace-inquiry
```

> Note: Some browser privacy settings or extensions may block GTM/GA4 requests. This only affects analytics testing, not the basic site layout.

---

## Deployment

This repo is deployed via **GitHub Pages**.

- GitHub Pages builds the site with Jekyll.
- The `main` branch is used as the source unless configured otherwise in GitHub Pages settings.
- Changes pushed to the repo are built by GitHub Pages and reflected on the live site after the build completes.
- `.nojekyll` should not be present, because Jekyll processing is required.

---

## Development notes

General guidelines for future updates:

- Keep shared page shell code in `_layouts/default.html`.
- Keep shared header/footer/navigation code in `_includes/`.
- Use page front matter to opt into page-specific styles, schema, or lightboxes.
- Prefer root-relative internal links and assets, for example:
  - `/style.css`
  - `/assets/logo.jpg`
  - `/gallery.html`
  - `/events/`
- Keep GTM and GA4 logic centralized through shared includes and GTM.
- Use `dataLayer.push()` for custom interaction tracking.
- Do not duplicate full HTML shell code inside individual pages.
- Keep Contact form labels/options in `_data/contact_form.yml` where possible.
- Use `page_styles` front matter and `_includes/styles-*.html` for page-specific
  CSS. Home uses `home_styles: true` instead; Events includes its styles directly
  in `events/index.html`. Home also includes the shared event-component styles
  directly.
- Both `sitemap.xml` and `sitemap.txt` are maintained manually and referenced by
  `robots.txt`. Keep their URL lists in sync when adding or removing public
  pages. Update the affected pages' `<lastmod>` dates in `sitemap.xml` when their
  content changes; `sitemap.txt` has no dates. Event changes can affect both Home
  and Events, so update both dates when applicable.

---

## Contributing

This repository primarily serves as the **source of the live site for Kiln Kissed Ceramics**. It is not currently open to outside contributions.

If you spot a typo, broken link, or accessibility issue and would like to help:

- You can open an issue on the repo, or
- Reach out directly through the contact details on the website.

---

## Content & Usage

All copy, design, and images in this repo are for **Kiln Kissed Ceramics**.

- © Kiln Kissed Ceramics by Bhavya Kothari and Bhavya Kothari. All rights reserved.
- Please **do not reuse photos or text** without explicit permission.

If you’d like to feature or share Kiln Kissed Ceramics, please link to the public site rather than copying content directly.
