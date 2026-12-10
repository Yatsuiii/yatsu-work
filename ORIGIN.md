# Origin

This site is the portfolio first built as a Claude Artifact:

- Artifact: https://claude.ai/artifact/SbndfBF2vcCWMA5PXt9saK (title "Raghav Sharma")
- Version used: 1796025384-c0a8, published 2026-11-30
- `original/artifact-index.html` is that version's `index.html` exactly as the Artifact service stores it (it includes the
  service's own wrapper around the page).

What changed between the Artifact and `site/`:

1. The publish-time wrapper (an extra doctype, head and body around the page) was removed so the page is a normal document.
2. Identity: the site is "Yatsu" with the full name "Raghav Sharma" shown beside it: page title, description, Open Graph
   title, JSON-LD (`alternateName`), the name label on the opening screen, the top-left button, and the heading of the
   plain-text view. `index.md` and `llms.txt` got the same heading.
3. Added: canonical URL and `og:url` for https://yatsu.work/, a small inline icon, a phone-width rule so the longer name label does
   not run into the top-right links, `_headers`, `robots.txt`, `sitemap.xml`.

Nothing else in the page was touched: design, copy and layout are the Artifact's. These data files are byte-identical to the
Artifact's (sha256):

```
42ccbac1e1314918563318f0fc9edf92be98fe4fa0d46b46566a530d9cc4937b  brain.txt
dae1bff38a9ae7c87955d7d873ae17e617f2302ba435b52abda29eaea4a2f746  cortex.txt
cab487e3095fd082186c593839ebc6d157f89550e463a7c272e03d253320de29  hero.txt
651ddf2db3e7c9255b43ef08105efcc732f6e700eb7adac02e21c4eb1389fad7  hero_s.txt
6e8d981a0531aba2f1fe902b054f942f25662c610cba8caaf38ad75227c623f0  vessels.json
```

## Later edits (2026-12-10, at the owner's request)

The self-description now says the owner is learning and diving deep into AI, neuroscience and psychology to understand
humans. Changed: the opening-screen tagline, the intro paragraph of the text view, the meta and Open Graph descriptions, the
first paragraph of `index.md` and the blockquote in `llms.txt`. Also, the three contact email links in the page body are
wrapped in `<!--email_off-->` so Cloudflare does not rewrite them into its obfuscated form. Project entries, work history and
education were not touched.
