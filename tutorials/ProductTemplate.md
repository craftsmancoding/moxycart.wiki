Your products are formatted with a template like any regular MODX page, but the main distinction is that a product uses "+" style placeholder tags (instead of the traditional "*" placeholder tags).

# Available Placeholders

## Primary 

* `[[+product_id]]`
* `[[+store_id]]`
* `[[+parent_id]]` The parent product, used only if the product is a variation (usually null)
* `[[+template_id]]` The id of the template selected to format the output
* `[[+asset_id]]` The id of primary asset for this product, used for a primary thumbnail. 
* `[[+name]]`
* `[[+title]]` Intended for use as the title in a browser.
* `[[+meta_keywords]]`
* `[[+description]]`
* `[[+content]]` the main content block
* `[[+type]]`
* `[[+sku]]` your (unique) product code.  Although uniqueness is encouraged, it is not enforced.
* `[[+sku_vendor]]` the SKU your vendor uses for the product (use this if you are reselling an item)
* `[[+alias]]` the URL-friendly name for your product, all lowercase using only alphanumeric characters, dashes, and underscores.
* `[[+uri]]` this combines the alias of the parent store and the product creating the relative URI (aka URL) for the product. This *must* be unique.
* `[[+track_quantity]]` simple 1 or 0 indicating whether the product is tracking inventory or not.
* `[[+qty_inventory]]` integer count of how many items you have in stock
* `[[+qty_alert]]` when your inventory level hits this number, generate an alert (only if track_inventory is enabled)
* `[[+qty_min]]` the minimum number of products that are added to the cart when the user purchases the product
* `[[+qty_max]]` the maximum number of product a user can add to their cart when purchasing the product.
* `[[+qty_backorder_max]]` when set, this would allow your inventory to dip negative for up to this amount.
* `[[+price]]` raw price for the product, stored as a number with 2 decimal places.  Use `calculated_price` to intelligently toggle between the price and the sale price.  The currency is defined in your Foxycart store.
* `[[+price_strike_thru]]` a number with 2 decimal places, intended for eye-candy for your templates where a higher price is shown crossed out 
* `[[+price_sale]]` a number with 2 decimal places indicating the price of your product when on sale.
* `[[+weight]]` a number with 2 decimal places indicating the weight of the product.  The unit of weight is defined in your Foxycart store.
* `[[+sale_start]]` optional date field (in YYYY-MM-DD) when this product goes on sale.
* `[[+sale_end]]` optional date field (in YYYY-MM-DD) when the sale for this product ends.
* `[[+category]]` the Foxycart category for this product.
* `[[+in_menu]]` 1 or 0 used to include a product in menu generation queries

## Supplemental 

In addition to the regular placeholders, a product may have additional placeholders depending on how you have defined it.

* **Custom Fields** : any custom fields that you have added to your product will have a placeholder available corresponding to the field slug.
* **Options** : any options that you have added to your product will have a placeholder available corresponding to the option slug, e.g. `[[+size]]`

-------------

# Sample Templates