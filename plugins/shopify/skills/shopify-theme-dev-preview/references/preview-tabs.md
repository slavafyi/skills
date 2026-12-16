# Preview tab selection

List tabs across all existing windows before navigating or opening anything.
If the user specified a profile, consider only tabs in that profile. Some tools
combine tabs from multiple profiles without showing their names. Use the existing
Shopify tabs to find the right session. The active tab may belong to a signed-out
profile. If equally suitable tabs could belong to different profiles, ask the user
to identify or focus the intended tab, then list tabs again.

## Reuse the storefront

Check `window.Shopify.theme.id` on all candidate tabs for the exact
`<store>.myshopify.com` domain before changing any of them. Prefer the development
theme, then the requested path among matching tabs. If the chosen storefront tab
shows a different theme, navigate it to the full remote preview URL.

Reuse the chosen tab for all requested product, collection, or other storefront
pages. Verify the store and theme after every navigation. Leave blank tabs,
unrelated pages, Admin, and other stores intact.

## Open a new preview only when needed

If no suitable storefront tab exists, prefer a Shopify Admin tab for the target
store, such as `admin.shopify.com/store/<store>/...`. Otherwise use an unambiguous
Shopify Admin or storefront tab in the user's Shopify session as the source.

1. Focus the chosen Shopify tab immediately before opening the remote preview.
2. Open the preview **from that tab**, immediately to its right in the same window
   and profile. Use an action tied to the source tab, such as opening a link from
   that page in a new tab. A generic new-tab command can use the default profile
   even after focus changes.
3. Identify the tab returned by the action or compare tab IDs before and after.
   Verify the store and theme there. Do not infer the profile or the new tab's
   identity from list order.

If there are no Shopify tabs, open the preview in a new tab in the current browser
profile when it is unambiguous. If the profile is unclear or the tool cannot open
from the chosen tab in that profile, ask the user to open the remote preview in
the intended profile, then find and reuse it. Do not try other profiles.
