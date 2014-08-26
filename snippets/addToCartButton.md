# addToCartButton

Generates an "Add to Cart" button for the current product. This will respond intelligently according to inventory, options, and bundled products.

## USAGE

Remember that you must supply a FULL URL if you want to use images for your "soldout" or "submit" buttons, so if you are referencing a local image, you'll want to use the assets_url System Setting with the *full* URL scheme:

    [[addToCartButton? &submit=`[[++assets_url? &scheme=`full`]]images/purchase.png`]]

* @param integer $product_id (defaults to current product)
* @param string $submit text/image to show as the submit button. If an image, a full URL with http:// must be specified. (default: Add to Cart)
* @param string $backorderSubmit text/image to show when you're in backorder territory: inventory qty is below zero, but within your backorder threshold. (defaults to the $submit argument)
* @param string $soldout text/image to show when product purchase is not possible due to inventory tracking being disabled or the inventory qty is below the backorder max threshold. If an image, a full URL with http:// must be specified.  (default: Sold Out)
* @param string $cssClassSoldout optional class for the soldout image
* @param string $cssClassSubmit optional class for the submit
* @param string $cssClassOptionLabel optional class for the label around the option label
* @param string $cssClassOptionSelect optional class for the option selects 
* @param string $tpl name of formatting chunk. (default: BuyButton)
* @param integer log_level -- you can set the logging level in your snippet to (temporarily) override the system default.
 
