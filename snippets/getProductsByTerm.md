# getProductsByTerm

Returns a list of products associated with the given Taxonomical Term ID (Requires the Taxonomies AddOn)

## Parameters

* @param string $outerTpl Format the Outer Wrapper of List (Optional)
* @param string $innerTpl Format the Inner Item of List
* @param int $term_id (optional: defaults to the current page id)
* @param int $limit Limit the result

## Usage

    [[!getProductsByTerm? &outerTpl=`sometpl` &innerTpl=`othertpl`]]

    [[!getProductsByTerm? 
        &term_id=`447` 
        &innerTpl=`<li><a href="[[+Product.uri]]">[[+Product.name]] ([[+Product.sku]])</a> Full sized: [[+Product.Image.url]] Thumbnail: [[+Product.Image.thumbnail_url]]</li>`]]
