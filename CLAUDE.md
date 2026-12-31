# CrewFuel Shopify theme

Shopify Online Store 2.0 theme based on **Dawn 15.4.0**. It is Liquid, plain CSS and plain JavaScript (custom elements). There is no build step, `package.json`, test suite or linter config in this repo.

The first commit (`0492562`) is the Dawn starting point. To see everything customised since then:

```sh
git diff --stat 0492562 HEAD
git diff 0492562 HEAD -- sections/main-product.liquid
```

## Running it

Use the Shopify CLI from the repo root:

```sh
shopify theme dev --store <store>.myshopify.com   # local preview
shopify theme check                               # lint Liquid and JSON
```

The subscription widget comes from the Recharge app, so test the product page and cart on a store where Recharge is installed.

## Structure

| Path | What it holds |
| --- | --- |
| `layout/theme.liquid` | Page shell: CSS variables, global scripts, and custom inline scripts (see below) |
| `layout/password.liquid` | Shell for the password page |
| `templates/*.json` | Which sections each page uses, in what order, with their content |
| `sections/` | Dawn sections plus the custom ones listed below |
| `sections/header-group.json`, `footer-group.json` | Header (announcement bar, header) and footer content |
| `snippets/` | Reusable partials called with `{% render %}`. All of them are Dawn's, some edited |
| `assets/` | CSS, JS and SVG icons, in one flat folder |
| `config/settings_schema.json` | Theme settings definitions |
| `config/settings_data.json` | Saved theme settings values, colour schemes and app embeds |
| `locales/` | Translations |

The theme editor writes to `templates/*.json`, `sections/*-group.json` and `config/settings_data.json`. Edits made there by hand can be overwritten, and copy or image changes usually belong in the editor.

Only the home page (`index.json`) and product page (`product.json`) use the custom sections. The other templates use standard Dawn sections.

## Custom sections

These 11 files do not exist in Dawn. "Home" and "Product" show where each is used now.

| Section | Purpose | Blocks | Home | Product |
| --- | --- | --- | --- | --- |
| `running-banner` | Scrolling strip of icons and text (CSS only) | `item` | Yes | |
| `multicolumn-videos` | Customer videos with poster and play button. Becomes a Swiper slider when there are more videos than columns, otherwise a grid | `stars` (max 1), `video` | Yes | Yes |
| `testimonials-slider` | Review slider with stars and "Verified Buyer" (Swiper) | `testimonial` | Yes | Yes |
| `testimonials-slider-cards` | Image cards in a slider (Swiper) | `card` | Yes | |
| `product-ingredients` | Ingredients either side of a product image, with stamps | `ingredient`, `button`, `stamp` | Yes | Yes |
| `product-table` | Three-column comparison table with ticks and crosses | `row`, `built_for`, `button` | Yes | Yes |
| `product-guarantee` | Guarantee panel with short selling points | `guarantee`, `button`, `plus_point` | Yes | Yes |
| `get-in-touch` | Image, text and a `mailto:` link (not a form) | none | Yes | Yes |
| `product-qualities` | Grid of icons with headings | `quality` | | Yes |
| `product-making` | Image beside a list of steps | `step` | | Disabled |
| `product-multicolumn-description` | Grid of cards with image, heading and text | `card` | | Disabled |

"Disabled" means the section is in the template but hidden in the theme editor.

## Dawn sections and snippets with custom changes

- `main-product`: new blocks `product_saving` (price and savings), `image_row` and `product_testimonial`; a font choice for collapsible tabs; sets `window.productData`; loads `subscription-gift-handler.js`.
- `image-banner`: separate mobile image, bottom image, text max width, `stars` and `image_heading` blocks, font and button colour settings.
- `image-with-text`: background settings, `point`, `review` and `plus_point` blocks, colour and font settings.
- `collapsible-content`: background settings, `button` and `plus_point` blocks, plus icon instead of the caret.
- `footer`: background image, logo, footer menu, `product_information` block (the FDA disclaimer).
- Smaller changes: `announcement-bar` (bold option), `header` (colours and fonts), `multicolumn` (image size), `newsletter` (font), `main-cart-items` (gift item, see below).
- Snippets: `buy-buttons`, `cart-drawer`, `price`, `icon-with-text`, `header-dropdown-menu`, `product-media-gallery`.
- Assets: `product-form.js` (gift logic), and small CSS edits in `base.css`, `collapsible-content.css`, `component-list-social.css` and `section-footer.css`.

## Subscription and free gift

When a customer buys the subscription product on a subscription, a free gift (shaker bottle) is added to the cart. The logic is spread over several files, so check all of them before changing one.

| File | Role |
| --- | --- |
| `config/settings_schema.json`, "Subscription Gift Settings" | Picks the subscription product, gift product, discount percentage, displayed price and button text |
| `layout/theme.liquid` | Exposes the settings as `window.subscriptionGiftSettings` and `window.themeSettings`; injects `subscription-widget.css` into the Recharge widget; hides the savings text when one-time purchase is selected |
| `assets/subscription-gift-handler.js` | Product page: watches the Recharge widget, adds the gift banner and serving info, adds or removes the gift when the selection changes |
| `assets/cart-gift-sync.js` | Every page: keeps the gift quantity equal to the subscription quantity, removes the gift if the subscription is gone, blocks checkout while syncing |
| `assets/product-form.js` | Blocks buying the gift by itself; adds the gift before redirecting when there is no cart drawer or notification |
| `assets/recharge-price-override.js` | Replaces the discounted price shown in the Recharge widget with the `product_discounted_price` setting. Display only |
| `snippets/buy-buttons.liquid` | Disables the button on the gift product; custom button text on the subscription product |
| `snippets/cart-drawer.liquid`, `sections/main-cart-items.liquid` | Replace the quantity and remove controls with a message on the gift line |

Shared state:

- `localStorage.allowFreeGiftAdd`: lets the gift past the block in `product-form.js`.
- `localStorage.subscriptionGiftState`: the last selection; `cart-gift-sync.js` ignores it on page load after one hour.
- The `cartUpdate` event from Dawn's `pubsub.js` triggers a gift sync.

The code depends on Recharge's markup: the `recharge-subscription-widget` element, `rc-*` class names, and the `rc-selected` attribute. A Recharge update can break it.

## Conventions in the custom sections

- CSS lives in a `{%- style -%}` block at the top of the section file, not in `assets/`.
- Class names include the section ID, for example `.product-table-{{ section.id }}__heading`, so that two copies do not clash.
- Every section has `color_scheme`, `padding_top` and `padding_bottom` settings. Mobile padding is 75% of the desktop value.
- Labels in custom schemas are plain English. Dawn's own use `t:` translation keys.
- Most breakpoints follow Dawn: 750px and 990px.
- Fonts are Bebas Neue for headings and Roboto for body text. Common colours are `#FEBC2F` (yellow), `#343A40` (dark grey) and `#E38D1F` (orange).
- `get-in-touch`, `image-with-text` and `collapsible-content` have a `section_id` setting that sets the HTML `id` for anchor links such as `#contact`. `theme.liquid` handles the smooth scrolling.
- Buttons in `product-table`, `product-ingredients`, `product-guarantee`, `image-with-text` and `collapsible-content` are links on most pages. On product pages they become add-to-cart buttons (class `*-atc-trigger`) that submit the main product form.
- Swiper 11 loads from the jsDelivr CDN in `theme.liquid` on every page.

## Things to watch for

Found by reading the code, not by testing on a store:

- **The gift on/off checkbox cannot turn the gift off.** `theme.liquid` uses `settings.enable_subscription_gift | default: true`, and Liquid's `default` also replaces `false`. It would need `allow_false: true`.
- **Fallback product IDs are hard-coded** in `theme.liquid`, `product-form.js`, `subscription-gift-handler.js` and `cart-gift-sync.js`. Keep them in step.
- **Some prices are hard-coded text:** "($32)" in `main-product.liquid`, and "$22", "30 Servings" and "$1.33 / Per Stick" in `subscription-gift-handler.js`. They do not follow product prices or settings.
- **The `discount_code` setting is not used** anywhere in the theme.
- **Bebas Neue and Inter load only from `image-banner` and `product-ingredients`.** Pages without either section, such as cart and collection pages, use a fallback font.
- **The sold-out check in `buy-buttons` uses inventory quantity**, not Dawn's `available`. A tracked product at zero stock shows as sold out even if "Continue selling when out of stock" is on.
- **The mobile product testimonial is rendered by the `image_row` block.** Without that block, the testimonial does not appear on mobile.
- **Add-to-cart button scripts are not scoped to their section.** If the same section is added twice on a product page, each copy's script binds to both buttons and submits the form twice per click. Only the `aria-disabled` check in `product-form.js` stops a second add, so keep that check.
