# addToCartButton

Generates an "Add to Cart" button for the current product. This will respond intelligently according to inventory, options, and bundled products.

## USAGE

Remember that you must supply a FULL URL if you want to use images for your "soldout" or "submit" buttons, so if you are referencing a local image, you'll want to use the assets_url System Setting with the *full* URL scheme:

    [[addToCartButton? &submit=`[[++assets_url? &scheme=`full`]]images/purchase.png`]]

* **&product_id** integer (defaults to current product)
* **&submit** string text/image to show as the submit button. _If an image, a full URL with http:// must be specified._ (default: Add to Cart)
* **&backorderSubmit** string text/image to show when you're in backorder territory: inventory qty is below zero, but within your backorder threshold. _If an image, a full URL with http:// must be specified._ (defaults to the $submit argument)
* **&soldout** string text/image to show when product purchase is not possible due to inventory tracking being disabled or the inventory qty is below the backorder max threshold. _If an image, a full URL with http:// must be specified._  (default: Sold Out)
* **&cssClassSoldout** string optional class for the soldout image
* **&cssClassSubmit** string optional class for the submit
* **&cssClassOptionLabel** string optional class for the label around the option label
* **&cssClassOptionSelect** string optional class for the option selects 
* **&tpl** string name of formatting chunk. (default: BuyButton)
* **&selectBeforeTpl** formatting string used for opening `<select>`.  For speed, this uses `str_replace` and _not the MODX PARSER!_ Available placeholders are `[[+slug]]`, `[[+cssClassOptionLabel]]`, `[[+cssClassOptionSelect]]`.  Default: `<label for="[[+slug]]" class="[[+cssClassOptionLabel]]">[[+name]]</label><select id="[[+slug]]" name="[[+slug]]" onchange="javascript:onchange_price(this);" class="cart-default-select [[+cssClassOptionSelect]]">`
* **&selectAfterTpl** formatting string used for closing </select>.  _NO PARSING! STRING ONLY!_ Default: `</select>`
* **&optionTpl** formatting string used for `<option>`.  For speed, this uses `str_replace` and _not the MODX PARSER!_  Available placeholders: `[[+slug]]`, `[[+modifiers]]`, `[[+name]]`. Default: `<option value="[[+slug]][[+modifiers]]">[[+name]]</option>`
* **&log_level** integer -- you can set the logging level in your snippet to (temporarily) override the system default.
 
