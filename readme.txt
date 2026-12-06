=== HDWebmobile Formula Pricing ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: dynamic pricing, price calculator, formula pricing, custom pricing, measurement price
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.4
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Price a product from numbers the customer enters, such as width and height, using your own formula, calculated safely on the server at add-to-cart.

== Description ==

HDWebmobile Formula Pricing lets customers enter measurements or quantities on the product page, and prices the product live from a formula you write using those field names (e.g. `10 + width * height * 0.05` for a custom-cut material priced by area). This is a common real need for stores selling custom-sized fabric, framed prints, engraved items, or anything priced by dimension or quantity, not just a flat number.

= Key Features =
* Add up to 6 numeric input fields per product (label, variable name, min/max bounds, default value)
* Write a formula referencing those fields by name -- validated for safety the moment you save it
* Live price preview on the product page as the customer types, computed server-side
* Optional minimum/maximum price clamps, so no combination of inputs can produce an unreasonable price
* Every field's min/max bounds are enforced again server-side at add-to-cart time, not just in the browser
* Field values show on the cart, checkout, and order screens exactly as entered

= Technical & Security Highlights =
* **Safe formulas.** Formulas may contain only numbers, your field names, + - * / and brackets. Anything else is rejected when you save. Formulas are never run as code.
* **Formula stays private.** The live price preview is calculated on your server, so the formula is never sent to the browser.
* **Checkout price recalculated on your server** from the product's own settings.
* **Block and classic Checkout.** The price is recalculated on your server whenever the cart is calculated, so it is the same on the block-based and the classic Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Simple products only in this version -- no variable-product support
* Formulas support only +, -, *, /, and parentheses (no exponents, square roots, or conditional logic) -- deliberately, since a richer grammar is a larger safety surface to get right
* No formula "test" button in the admin beyond the save-time validation -- if a formula is rejected, the error message names exactly what's wrong (an unknown variable, a bad character, division by zero with the values you tried)
* Requires a Regular Price to be set on the product (even a nominal placeholder) -- this is standard WooCommerce behavior for any product with no price at all, not something this plugin can work around

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-formula-pricing/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-formula-pricing/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-formula-pricing` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Edit a simple product, open its new "Formula Pricing" tab under Product Data, add your fields and formula.
4. On the product's "General" tab, set a Regular Price -- WooCommerce hides the entire purchase form on a product with no price at all, even with formula pricing enabled, so enter at least a nominal placeholder amount (it will be overridden the moment a customer enters a value).

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. The price is recalculated on your server whenever the cart is calculated, so it is the same on the block-based and the classic Checkout.

= Will it work with my theme? =
The input fields and live price preview is added through WooCommerce's standard product-page hooks, so it works with classic themes and with block themes that use WooCommerce's product templates. If your theme or page builder replaces the product page with its own layout, it may not appear. Ask in the support forum and include your theme name.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Add your input fields =
On a simple product's "Formula Pricing" tab, click "+ Add Field" for each number the customer should enter (e.g. "Width in cm" with variable name `width`). Set a minimum, an optional maximum, and a default value for each.

= 2. Write the formula =
In the Formula box, write an expression using your field names exactly as shown, e.g. `10 + width * height * 0.05`. Save the product -- if the formula uses anything other than your field names, numbers, and `+ - * / ( )`, you'll see exactly what's wrong and the formula won't be saved until it's fixed.

= 3. What the customer sees =
The product page shows your input fields above the Add to Cart button, with a live estimated price that updates as they type. The real price is confirmed the moment the product is actually added to the cart.

= 4. Keeping prices sane =
Set an optional minimum and/or maximum price on the same tab -- no matter what a customer enters (within their allowed field ranges), the final price is clamped to stay within those bounds.

== Screenshots ==

1. The Formula Pricing tab on a product's edit screen -- fields and formula configuration.
2. The customer-facing input fields and live price preview on the product page.
3. A cart line item showing the entered measurements alongside the computed price.

== Changelog ==

= 1.0.4 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.3 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.2 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: per-product numeric input fields, safe formula evaluation via a hand-written tokenizer and recursive-descent parser (no eval()), server-side live price preview via AJAX, min/max price clamping, field values shown on cart/checkout/order screens.
