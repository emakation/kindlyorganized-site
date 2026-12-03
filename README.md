# Kindly Organized (`kindlyorganized.com`)

Static storefront and direct-response landing page for **Kindly Organized**—a monochrome, minimal-ink printable and interactive fillable PDF execution system hosted on Netlify and connected to Gumroad checkout.

## Overview

- **Live Domain:** `https://kindlyorganized.com`
- **Hosting:** Netlify (static deployment from `main` branch, zero build step)
- **Checkout & Fulfillment:** Gumroad (`kindlyorganized.gumroad.com`) via overlay/direct links
- **Formats Supported:** US Letter (`8.5 x 11 in`) and A4 (`210 x 297 mm`) in both `Print_Ready` and interactive `Fillable` (AcroForm) PDFs

## Repository Structure

```text
kindlyorganized-site/
├── index.html          # Main landing page, 6-pack catalog, preview grid, lead form & GA4 events
├── sitemap.xml         # Public XML sitemap for Google Search Console
├── robots.txt          # Crawler instructions and sitemap reference
├── assets/
│   └── previews/       # Rendered PNG page thumbnails for the interactive "See Inside" grid
└── README.md           # Project structure, deployment notes, and pre-launch checklist
