# getTaxonomies

Returns a list of taxonomies.

## Available Placeholders

    id, pagetitle
    use as [[+pagetitle]] on Template Parameters

## Parameters

* @param string $outerTpl Format the Outer Wrapper of List (Optional)
* @param string $innerTpl Format the Inner Item of List
* @param string $sort column to sort by (default: pagetitle)
* @param string $dir ASC (default) or DESC
* @param integer $limit the max number of records
* @param integer $start the offset

## Usage

    [[!getTaxonomies? &outerTpl=`sometpl` &innerTpl=`othertpl` &limit=`0`]]
