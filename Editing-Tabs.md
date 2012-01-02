Changing the tab labels can be done by making a small change to the template that you're using by editing the HTML. 
All templates are under a /templates folder, and then under there is the template sets, one of which will be the one you're using for your site ("deluxe" is the most common, but check under Tools->eCommerce->Admin Panel->Configuration->Appearance->Store Template). 

Below that folder is a file called **index.tpl.php**

There is a set of lines (starting around line 152) that read:

    <div id="nav" class="rounded-top">
    <ul>
    <li id="products"><a href="index.php"></a></li>
    <li id="newProducts"><a href="<?= _xls_custom_page_url('new') ?>"><?php _xt('New Products'); ?></a></li>
    <li id="topProducts"><a href="<?= _xls_custom_page_url('top') ?>"><?php _xt('Top Products'); ?></a></li>
    <li id="promotions"><a href="<?= _xls_custom_page_url('promo') ?>"><?php _xt('Promotions'); ?></a></li>
    <li id="contact"><a href="index.php?xlspg=contact_us"><?php _xt('Contact'); ?></a></li>
    <li id="search"><?php $this->searchPnl->Render(); ?></li>
    </ul>				
    </div>


These are your tabs. You can change any of these by changing the word inside the xls_custom_page_url command to match your "key" in your custom pages, and then the _xt() command can be changed to show the actual label that appears on the tab. Please note that you can leave the id= string as-is in the beginning of each line these codes correspond to CSS formatting and changing them may have adverse effects on display.

(Note older templates may use _p() instead of _xt() for string printing)

