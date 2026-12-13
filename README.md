# Apex documentation site

Static HTML documentation for [Apex](https://apex.dakidarts.com), the technical editorial
portfolio, CV and staff studio for Django.

Live: <https://apex.dakidarts.com>
Demo: <https://demo-apex.dakidarts.com>

This directory is its own Git repository. It is generated from
`scripts/build_documentation.py` in the main Apex checkout; do not hand-edit
the generated HTML.

## Publish

Use a static host (Cloudflare Pages or equivalent):

- Repository: `git@github.com:dakidarts/apex-docs.git`
- Build command: none
- Output directory: repository root
- Custom domain: `apex.dakidarts.com`

Every push to `main` deploys. The site uses relative links. Pages render from
`file://`, but the client-side search index needs HTTP.

## Regenerate

```bash
cd /path/to/apex
.venv/bin/python scripts/build_documentation.py
# codester edition:
.venv/bin/python scripts/build_documentation.py --edition codester
```

Then commit inside this directory and push.

## Structure

- `index.html` — landing page
- `features.html`, `overview.html`, `installation.html`, `configuration.html`
- `content-studio.html`, `email-studio.html`, `newsletter.html`, `commerce.html`
- `operations.html`, `deployment.html`, `licensing.html`, `distribution.html`, `testing.html`, `reference.html`
- `assets/` — CSS, JS, logos, live preview and generated screenshots
- `search-index.json` — client-side search
- `sitemap.xml`, `robots.txt`, `_headers`, `404.html`
