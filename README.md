<p align="center"><img src="assets/logo.svg" alt="Apex" width="320"></p>

<h1 align="center">Apex — Digital Agency Platform for Django</h1>

<p align="center"><strong>The agency site and studio, not just another template.</strong><br>
A sellable Django application: services, work, journal, shop and bookings, with a full Content Studio,
Email Studio, Banner Studio, media library, commerce and operations console — wired end to end.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Django-5.2-092e20?style=flat-square&logo=django" alt="Django 5.2">
  <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python" alt="Python 3.12+">
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQLite-supported-lightgrey?style=flat-square&logo=sqlite" alt="SQLite supported">
  <img src="https://img.shields.io/badge/LicenseHub-Dakidarts-99ea48?style=flat-square" alt="Dakidarts LicenseHub">
  <img src="https://img.shields.io/badge/Codester-edition-7b2ff7?style=flat-square" alt="Codester edition">
  <img src="https://img.shields.io/badge/tests-300%2B-brightgreen?style=flat-square" alt="300+ tests">
</p>

<p align="center"><img src="assets/preview.jpg" alt="Apex homepage preview" width="900"></p>

<p align="center">
  <a href="https://apex.dakidarts.com">Documentation</a> ·
  <a href="https://demo-apex.dakidarts.com">Live demo</a> ·
  <a href="https://dakidarts.com/shop/apex/">Buy on Dakidarts</a>
</p>

## What ships

| Area | Highlights |
| --- | --- |
| **Public site** | Services, projects, journal, shop, bookings, CV, FAQ, jobs, help centre, search, six locales with RTL |
| **Content Studio** | Full-screen section editor: structure rail, Theme/SEO/history/settings panels, live device preview, drafts, revisions, reusable sections, media picker |
| **Email Studio** | Full-screen WYSIWYG block editor (17 block types incl. hero, video, gallery, product), every built-in transactional email customisable, provider adapters, campaigns, tracking and delivery logs |
| **Banner Studio** | Announcement, inline and popup templates with a preset library, rich body copy, image/video support, scheduling, targeting and telemetry |
| **Media library** | Folders, upload, rich asset drawer (telemetry, usages, activity), local disk or S3 + CloudFront with one-click sync and CDN-only delivery |
| **Commerce** | Stripe, PayPal and Flutterwave with verified webhooks, partial refunds, coupons, invoices and tokenised downloads |
| **Operations** | Bookings, support tickets, service requests, proposals, delivery projects, newsletter, analytics, notifications, audit log and health checks |
| **Account portal** | Rich sidebar with profile photo, orders, downloads, wishlist, projects, proposals, invoices, security and sessions |

Everything is rebrandable from Settings — name, logo, domain, colours, fonts, copy, contact data,
socials, payments, email providers, storage and CDN — without editing code.

## Quickstart

```bash
git clone git@github.com:dakidarts/apex-webapp.git apex
cd apex
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
DEMO_ACCOUNT_PASSWORD=apex-demo python manage.py seed_apex --demo
python manage.py runserver 8051
```

Open <http://127.0.0.1:8051/> for the site and `/space/` for the studio
(owner: `owner@apex.studio`).

## Editions

| Edition | Behaviour |
| --- | --- |
| `dakidarts` | Dakidarts LicenseHub enforced in code; signed releases and 12 months of updates |
| `codester` | No Dakidarts runtime lock; Codester marketplace licence applies |
| `demo` | Read-only public preview |

## Screenshots

| Content Studio | Email Studio |
| --- | --- |
| ![Content Studio](assets/screens/studio.jpg) | ![Email Studio editor](assets/screens/email-editor.jpg) |

| Banner Studio | Media library |
| --- | --- |
| ![Banner Studio](assets/screens/banner-studio.jpg) | ![Media library drawer](assets/screens/media-library.jpg) |

| Commerce | Help centre |
| --- | --- |
| ![Checkout](assets/screens/commerce.jpg) | ![Help centre](assets/screens/help.jpg) |

| Sign in | Account portal |
| --- | --- |
| ![Sign in](assets/screens/sign-in.jpg) | ![Account](assets/screens/account.jpg) |

## This repository

Static HTML documentation for [Apex](https://apex.dakidarts.com). This directory is its own Git repository
(`git@github.com:dakidarts/apex-docs.git`). It is generated from
`scripts/build_documentation.py` in the main Apex checkout; do not hand-edit the generated HTML
(this README is generated too — edit the template in the builder).

### Publish

Use a static host (Cloudflare Pages or equivalent): build command **none**, output directory
**repository root**, custom domain `apex.dakidarts.com`. Every push to `main` deploys.
The site uses relative links and renders from `file://`, but the client-side search index needs HTTP.

### Regenerate

```bash
cd /path/to/apex
APEX_SCREENSHOT_BASE=http://127.0.0.1:8051 APEX_SCREENSHOT_EMAIL=owner@apex.studio \
APEX_SCREENSHOT_PASSWORD=apex-demo node tools/capture-docs-screenshots.mjs
.venv/bin/python scripts/build_documentation.py --output documentations --edition dakidarts
```

Then commit inside this directory and push.

### Structure

- `index.html` — landing page with screenshot gallery
- `features.html`, `overview.html`, `installation.html`, `configuration.html`
- `content-studio.html`, `email-studio.html`, `media-library.html`, `newsletter.html`, `commerce.html`
- `operations.html`, `deployment.html`, `licensing.html`, `distribution.html`, `testing.html`, `reference.html`
- `assets/` — CSS, JS, logos, live preview and generated screenshots
- `search-index.json` — client-side search
- `sitemap.xml`, `robots.txt`, `_headers`, `404.html`
