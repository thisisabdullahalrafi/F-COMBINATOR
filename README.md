# F Combinator — Official Website

**URL:** https://fcombinator.vercel.app/  
**Brand:** F Combinator · Technology · Innovation · Impact  
**Identity:** Technology Builder Community  
**Base:** Lalmohan Upazila, Bhola District, Bangladesh

## Architecture (important)

Routine content and SEO updates = **edit only `index.html`**.

```
fcombinator-final/
├── index.html           ← All page content, metadata, JSON-LD, sections
├── robots.txt           ← One-time setup
├── sitemap.xml          ← One-time setup (single URL)
├── site.webmanifest     ← One-time setup
└── README.md
```

- CSS, JS, and design system are **inside `index.html`** (self-contained).
- Images and fonts load from external URLs (no local asset folder).
- No build step. No extra dependencies.

## Deploy (Vercel)

1. Upload this folder to GitHub (or drag into Vercel).
2. Framework preset: **Other** (static HTML).
3. Deploy.
4. Confirm:
   - https://fcombinator.vercel.app/
   - https://fcombinator.vercel.app/robots.txt
   - https://fcombinator.vercel.app/sitemap.xml

## Google Search Console

1. Add property: `https://fcombinator.vercel.app/`
2. Verify ownership
3. Submit sitemap: `sitemap.xml`
4. URL Inspection → Request indexing for `/`

## Positioning

F Combinator is a **technology builder community**.  
It is **not** a startup accelerator, incubator, or investment firm.

## Contact

services.fcombinator@gmail.com  
+880 1973-226750 · +880 1743-004714
