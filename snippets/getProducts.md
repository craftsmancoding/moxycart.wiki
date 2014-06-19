# getProducts

Returns a list of products.

## Available Placeholders

product_id,alias,content,name,sku,type,track_inventory,qty_inventory,qty_alert,price,category,uri,is_active,seq,calculated_price,calculated_price,
use as [[+name]] on Template Parameters

## Parameters

* @param string $outerTpl Format the Outer Wrapper of List (Optional)
* @param string $innerTpl Format the Inner Item of List
* @param boolean $is_active Get all active records only
* @param integer $log_level 4 = debug. Defaults to system setting
* @param mixed $log_target Defaults to system setting.
* @param int $limit Limit the records to be shown (if set to 0, all records will be pulled)
* @param int $firstClass set class name on the first item (Optional)

## Usage

    [[!getProducts? &outerTpl=`sometpl` &innerTpl=`othertpl` &limit=`0`]]
