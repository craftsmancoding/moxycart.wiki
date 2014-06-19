# getProductTerms

Returns a list of product_terms, e.g. for a tag cloud or a category list

## Available Placeholders

    id, product_id, term_id,term,properties
    
    use as [[+term]] on Template Parameters
    
## Parameters

* @param integer $product_id get records for this specific product (default: current product)
* @param mixed $taxonomy_id if present, results will be restricted to this taxonomy(ies). Array, or comma-separated string
* @param string $outerTpl Format the Outer Wrapper of List (Optional)
* @param string $innerTpl Format the Inner Item of List
* @param int $limit Limit the result

## Usage

    [[!getProductTerms? &product_id=`[[+product_id]]` &outerTpl=`sometpl` &innerTpl=`othertpl` &limit=`0`]]
