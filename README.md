# Shopify Performance Toolkit

Snippets and checklists I use when a client store feels slow. The goal is
simple: the product image and price should be visible fast, and nothing
below the fold should block them.

## Snippets

| File | What it does |
|---|---|
| `snippets/responsive-image.liquid` | Responsive `srcset` image with lazy loading and aspect-ratio space reserved |
| `snippets/preload-hero.liquid` | Preloads the hero/LCP image only on the template that uses it |

## Docs

- `docs/speed-audit-checklist.md` — the order I check things in, fastest win first
- `docs/app-audit.md` — how to find which apps are actually slowing a store down

## Rules of thumb

1. The largest image on the page (LCP) should never be lazy-loaded.
2. Every image needs width/height or an aspect ratio, or the page jumps (CLS).
3. Apps add scripts to every page, even pages that do not use them. Audit before adding.
4. A section that is not on the page should not load its CSS or JavaScript.

Built by [Ali Hassan](https://github.com/engr-alihassan), Shopify developer since 2018.
