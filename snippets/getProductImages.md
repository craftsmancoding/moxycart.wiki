# getProductImages


Returns a list of product_images.

## Available Placeholders

e.g. to format the large image: 

    <img src="[[+Asset.url]]" width="[[+Asset.width]]" 
          height="[[+Asset.height]]" alt="[[+Asset.alt]]" />

Thumbnail:

    <img src="[[+Asset.thumbnail_url]]" />

If needed, include the System Settings (double ++) :

    [[++moxycart.thumbnail_width]]
    [[++moxycart.thumbnail_height]]

e.g. 

    <img src="[[+Asset.thumbnail_url]]" width="[[++moxycart.thumbnail_width]]" 
        height="[[++moxycart.thumbnail_width]]" alt="[[+Asset.alt]]"/>

## Parameters

* @param integer $product_id of the product whose images you want. Defaults to the current product (if used in a product template)
* @param string $outerTpl Format the Outer Wrapper of List (Optional)
* @param string $innerTpl Format the Inner Item of List
* @param boolean $is_active Get all active records only
* @param int $limit Limit the records to be shown (if set to 0, all records will be pulled)

## Usage


To get all Images on certain product

    [[!getProductImages? 
        &product_id=`[[+product_id]]` 
        &outerTpl=`sometpl` 
        &innerTpl=`othertpl` 
        &firstCLass=`first` 
        &is_active=`1` 
        &limit=`0`]]

