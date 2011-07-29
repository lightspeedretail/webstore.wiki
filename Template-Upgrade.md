# Upgrade to Web Store 2.1 Templates

# Introduction

This document will detail the upgrade directions to upgrade your theme/look and feel if you have modified or created your own set. The document will be split between mandatory template changes, verses optional template changes that are only relevant to the pre-defined themes that we have available. Mandatory changes are required in order for Web Store 2.1 to function properly.

## Helpful Hint

If you are receiving white screens, AJAX errors or other upgrade issues, run an Upgrade Check on your site to see what upgrade items may have been missed. Use your store URL with /install.php?check   (i.e. http://store.example.com/install.php?check or http://www.example.com/store/install.php?check depending on your setup)

## Mandatory Changes


### cart.tpl.php

<b>Change the line</b>

     <div style="position: relative; top: -53px;">

<b>To</b>

     <div class="receipt_checkout_continue rounded-bottom">

### cart_item.tpl.php

<b>Change the line</b>

	<p class="price"><?= _xls_currency($_ITEM->Sell) ?>
	<?= ($_ITEM->SellDiscount > 0)?sprintf("<br/><strike>%s</strike>" , _xls_currency($_ITEM->SellBase) ):"";  ?>
	</p>

<b>To</b>

	<p class="price">
	<?= ($_ITEM->Discounted)?_xls_currency($_ITEM->SellDiscount) . sprintf("<br/><strike>%s</strike>" ,  _xls_currency($_ITEM->SellBase)):_xls_currency($_ITEM->Sell);  ?>
	</p>

### checkout.tpl.php

<b>Add the following line right above <?php $this->pnlShipping->Render(); ?></b>

	<?php if(isset($this->pnlPromoCode) && ($this->pnlPromoCode->Visible)): ?>
	<?php $this->pnlPromoCode->Render() ?>
	<?php endif; ?>

### email_header.tpl.php

<b>Add the following line to the very bottom of this file</b>

	<td style="padding:15px;" width="780px">

### generic_cart_item.tpl.php

<b>Change the line</b>

	<p class="price"><?= _xls_currency($_ITEM->Sell) ?><?= ($_ITEM->SellDiscount > 0)?sprintf("<br/><strike>%s</strike>" , _xls_currency($_ITEM->SellBase) ):"";  ?></p>

<b>To</b>

	<p class="price"><?= ($_ITEM->Discounted)?_xls_currency($_ITEM->SellDiscount) . sprintf("<br/><strike>%s</strike>" , _xls_currency($_ITEM->SellBase) ):_xls_currency($_ITEM->Sell);  ?></p>

### myaccount.tpl.php

<b>Change</b>

	<?php foreach($this->orders as $order): ?>
	<a href="index.php?xlspg=order_track&getuid=<?= $order->Linkid ?>"><?=  $order->IdStr  ?></a><br/>
	<?php endforeach; ?>

<b>To</b>

	<table width='100%'>
	<?php foreach($this->orders as $order): ?>
	<tr>
	<td><a href="index.php?xlspg=order_track&getuid=<?php _xt($order->Linkid); ?>"><?php _xt($order->IdStr);?></a></td>
	</tr>			
	<?php endforeach; ?>
	</table>

### product_detail_additional_images.tpl.php

<b>Change</b>

	<a href="#" <?php $_CONTROL->Form->pxyEnlarge->RenderAsEvents($img->Rowid) ?>><img src="<?= Images::GetUrl($img->Rowid , Images::SMALL); ?>" alt="" class="" style="height: 40px; width: 40px;"/></a>

<b>To</b>

	<a href="#" <?php $_CONTROL->Form->pxyEnlarge->RenderAsEvents($img->Rowid) ?>><img src="<?= Images::GetUrl($img->Rowid , Images::SMALL); ?>" alt="" class="" style="<?php echo "height: "._xls_get_conf("MINI_IMAGE_WIDTH")."px; width: "._xls_get_conf("MINI_IMAGE_HEIGHT")."px;" ?>"/></a>

### searchbox.tpl.php

<b>Add the following to the top of the file between the <?php and ?> areas

	$this->misc_components['advanced_search']->SetCustomStyle('margin-left','-3px'); 
	if (QApplication::IsBrowser(QBrowserType::Firefox)) 
	$this->misc_components['search_img']->SetCustomStyle('margin-left','-5px');

<b>Add the following line after <?= $this->misc_components['search_img']->Render(); ?>, just before span

	<?= $this->misc_components['advanced_search']->Render(); ?>


### webstore.css

<b>Add the following CSS class</b>

	.receipt_checkout_continue {
		position: relative; 
		top: -53px;
	}
	
	
<b>Change</b>

	.products_sliber_theme_bg

<b>to</b>
	
	.products_slider_theme_bg


### /templates/(yourtemplatename)/css

Make sure you've added the adv_search.png from the installer to the "images" subfolder under your templates/css folder

## Optional Changes

If you are translating terms or verbiage on Web Store, whether it be to a different phrase or another language, all template files need to be modified. The modification would be the same for all templates, simply replace all occurrences of the _p function with the _xt function. If you are logged in via ssh to your web server, you can use tools built into the operating system to find and replace any occurrences of _p( with _xt( . If you are using a text editing utility like Textwrangler, BBEdit, Coda or Dreamweaver, you would need to open all files within your current template folder, and do a find and replace on all files with the same terms.