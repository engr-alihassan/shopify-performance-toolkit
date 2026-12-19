# Shopify speed audit checklist

The order I check a slow store in — biggest, cheapest wins first.

## 1. Images (usually the biggest win)
- [ ] Hero/LCP image is **not** lazy-loaded and is preloaded on that template only
- [ ] Every image has width/height or aspect-ratio (no layout shift)
- [ ] Product images use `srcset`, not one huge file for every screen
- [ ] No image is uploaded larger than it is ever displayed

## 2. Apps
- [ ] List every installed app; remove apps the store no longer uses
- [ ] In **Settings > Apps**, check which Extensions/Functions/Pixels are active
- [ ] Check whether an app loads scripts on pages that never use it
- [ ] Replace an app with a theme section when the feature is simple
      (announcement bar, FAQ, badges, countdown)

## 3. Theme code
- [ ] Sections load their own CSS/JS only when the section is on the page
- [ ] No jQuery if the theme does not need it
- [ ] No render-blocking custom fonts; use `font-display: swap`
- [ ] Unused theme blocks cleaned up — a theme can hold at most
      **300 theme blocks**, and every file in `/blocks` counts,
      including AI-generated and unused blocks

## 4. Product page
- [ ] Variant picker does not load every variant/product up front
      (combined listings: load the selected child only)
- [ ] Reviews, recommendations and recently-viewed load after main content
- [ ] Sticky add-to-cart uses IntersectionObserver, not scroll listeners

## 5. Measure honestly
- [ ] Test on a mid-range Android phone on 4G, not office Wi-Fi
- [ ] Compare before/after on the same template and same products
- [ ] Watch real-user data (Shopify analytics / Web Vitals), not one lab score
