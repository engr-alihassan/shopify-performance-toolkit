# Auditing Shopify apps before blaming the theme

Many "slow store" and "checkout is broken" problems are app problems.
Before changing theme code, check what is actually switched on.

## Where to look

**Settings > Apps** in the Shopify admin. Selecting an installed app shows:

- Which **Extensions** are active across checkout, online store,
  customer accounts and POS
- Which **Functions** power checkout, discounts, shipping and payments
- Which Extensions/Functions are **inactive** — installed but not activated
- Which apps collect data through **Pixels**, and their connection status

## Questions to ask for every app

1. Is this app still used, or was it installed for a one-time campaign?
2. Does it load scripts on every page, or only where its feature appears?
3. Can a theme section replace it? Announcement bars, FAQs, product badges
   and free-shipping bars are usually a section, not an app subscription.
4. If checkout discounts or shipping misbehave, is a Function from this app
   active — and is it configured the way the merchant thinks it is?
5. If Klaviyo and Shopify reports disagree, is Klaviyo customer-event
   data sharing connected? When it is, Klaviyo appears as a channel in
   Shopify marketing attribution reports.

## Removing an app safely

1. Note where its feature appears on the storefront.
2. Remove its theme embeds/blocks first, then uninstall.
3. Check the product page, cart and checkout after removal.
4. Some apps leave code in the theme — search the theme for the app name.
