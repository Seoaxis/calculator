# Love Percentage Calculator — Site Documentation

## File Structure

```
/
├── index.html      ← Entire site (single-file SPA with JS router)
├── robots.txt      ← Crawler directives + sitemap pointer
├── sitemap.xml     ← All 24 URLs with priority/changefreq
└── README.md       ← This file
```

## Architecture

The site uses **client-side routing** inside a single HTML file:
- No build step required — deploy index.html as-is to any static host.
- Each "page" is a JavaScript function that returns an HTML string.
- The router maps URL paths to render functions and uses `history.pushState`.
- All SEO meta tags (title, description, canonical, OG) are updated dynamically on navigation.
- Structured data (JSON-LD) is injected/removed per page.

## How to Edit Content

### Change the algorithm
Edit `calcNameLove()` and `calcNameLoveSteps()` in the `<script>` block.
The quiz scoring is in `calcQuizLove()`.

### Change page copy
Each page is rendered by a named function:
- Homepage: `renderHome()`
- Methodology: `renderMethodology()`
- FAQ: `renderFAQ()` — questions defined in `homeFAQs()` and `allFAQs()`
- Long-tail pages: `renderLongTail(key)` — content in the `pages` object inside that function

### Add a new long-tail page
1. Add a route to the `routes` object: `'/your-slug': () => renderLongTail('your-key')`
2. Add the page content to the `pages` object inside `renderLongTail()`
3. Add meta data to `ltMeta`
4. Add the URL to `sitemap.xml`
5. Link from the hub page (`renderRelated()`) and footer

### Change colours / fonts
All design tokens are in `:root {}` at the top of the `<style>` block.

## Deploying

Drop `index.html`, `robots.txt`, and `sitemap.xml` onto any static host
(Netlify, Vercel, Cloudflare Pages, GitHub Pages, etc.).

**Required server config:** For client-side routing to work on direct URL access,
configure your host to serve `index.html` for all paths (SPA fallback):

- Netlify: add a `_redirects` file: `/* /index.html 200`
- Vercel: add `vercel.json` with rewrites
- Apache: add `.htaccess` with `FallbackResource /index.html`
- Nginx: add `try_files $uri /index.html`

## Performance Notes

- Total JS payload: ~12 KB (no framework, no dependencies)
- Single external dependency: Google Fonts (preconnected, non-blocking)
- All calculations: browser-side only, zero server round-trips
- Layout Shift: none (no image loading, no async font swap after paint)

## SEO Checklist

- [x] Unique title + meta description per page
- [x] One H1 per page
- [x] Canonical tags (updated dynamically)
- [x] Open Graph + Twitter card tags
- [x] FAQPage JSON-LD (home + FAQ pages)
- [x] SoftwareApplication JSON-LD (global)
- [x] BreadcrumbList schema (inner pages)
- [x] robots.txt
- [x] sitemap.xml with priorities
- [x] Semantic HTML (nav, main, footer, section, article)
- [x] Skip navigation link
- [x] ARIA labels on interactive elements
- [x] Accessible form labels

## Customisation Checklist Before Launch

- [ ] Replace `lovepercentagecalc.com` with your actual domain (25+ occurrences in sitemap + meta)
- [ ] Add real analytics snippet (Plausible / Fathom recommended)
- [ ] Connect contact form to a real backend (Formspree, Netlify Forms, etc.)
- [ ] Update `lastmod` dates in sitemap.xml
- [ ] Add a favicon (32×32 and 192×192 PNG minimum)
- [ ] Configure SPA fallback on your host (see Deploying section above)
