//todo: this needs to be cleaned up a bit

You can display slashed prices in your product detail page and the product grid with a few template changes. This feature requires you to use the Web Price field in your product card with your discounted or sale price, and will show the regular Sell Price as the "normal" price with a slash.

To use them in some sort of a "prices slashed" labeling, you can remove a commented field which exists in your /templates/(templatename)/product_detail.tpl.php template. 

### Showing slashes in pricing details

Note around lines 79-83 you have the following code:

    <!--  
    <div class="price_reg"><?php _p("Regular Price"); ?> : <strike><?= _xls_currency($this->prod->Sell) ; ?></strike></div>
    -->
	
If you remove the <!-- and --> comment lines, it will display the regular price with a slash above your web sell price. You can change the labeling for your needs as well.

### Showing slashes in product grid cells
If you wanted to change the grid when you're browsing, that file is <b>product_list_item.tpl.php</b> which is the template for the individual "cell" in the grid.

The code:

    <div class="product_cell_price rounded"><a href="<?php _xt($_ITEM->Link); ?>"><?= _xls_currency($_ITEM->Price); ?></a></div>

on line 36 can be replaced with:

    <div class="product_cell_price rounded"><a href="<?php _xt($_ITEM->Link); ?>"><?php if ($_ITEM->SellWeb<$_ITEM->Sell) echo '<strike>'._xls_currency($_ITEM->Sell).'</strike> '._xls_currency($_ITEM->SellWeb); else echo _xls_currency($_ITEM->Price); ?></a></div>

You can also use coloring with in the HTML/CSS similar to this: http://store.dunbarcycles.com or http://www.defconproshop.com/index.php?search=onsale

### Showing a percentage off in the product grid

To calculate a percentage off, you can do this:

this is an example of the entire line 35 in <b>product_list_item.tpl.php</b>

    <div class="product_cell_price rounded"><a href="<?php _xt($_ITEM->Link); ?>"><?= _xls_currency($_ITEM->SellWeb); ?><?php if ($_ITEM->SellWeb<$_ITEM->Sell) echo " (".round((-100*(1-($_ITEM->Sell/$_ITEM->SellWeb))),0)."% off)"; ?></a></div>

Which would display a percentage discount calculated next to the price.


