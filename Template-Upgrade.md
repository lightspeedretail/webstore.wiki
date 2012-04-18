# Template Upgrade Guide

### Note this document is being reformatted -- 4/17

# Introduction

This document will detail the upgrade directions to upgrade your theme/look and feel if you have modified or created your own set. The document will be split between mandatory template changes, verses optional template changes that are only relevant to the pre-defined themes that we have available. Mandatory changes are required in order for Web Store 2.1 to function properly.

This document covers all template changes from 2.0.7 all the way to the most recent version. This document is useful for those upgrading from 2.0.9 directly to the most recent Web Store version.

## Helpful Hint

If you are receiving white screens, AJAX errors or other upgrade issues, run an Upgrade Check on your site to see what upgrade items may have been missed. Use your store URL with /install.php?check   (i.e. http://store.example.com/install.php?check or http://www.example.com/store/install.php?check depending on your setup)

### THE FOLLOWING CHANGES ARE FROM 2.0.7 TO 2.0.8

No template changes were made


## THE FOLLOWING CHANGES ARE FROM 2.0.8 TO 2.0.9

### email_header.tpl.php

Add the following to the top of the file, where HTML code begins:

	<html>
	<head>

Add the following after the </style> tag:

	</head>
	<body>	
	<div>

#THE FILES BELOW ARE REQUIRED ONLY FOR GIFT REGISTRY UPGRADES:

### gift_search_detail_item.tpl.php

<b>Change the line</b>

	<a href="<?= $_ITEM->Prod->Link ?>"><img src="<?= $_ITEM->Prod->SmallImage ?>" class="gregistry_img" /></a>
	<p class="product"><a href="<?= $_ITEM->Prod->Link ?>"><?= _xls_truncate($_ITEM->Prod->Name , 50) ?></a>

TO:

	<a href="index.php?product=<?= $_ITEM->Prod->Code ?>&ajax=true" class="iframe"><img src="<?= $_ITEM->Prod->SmallImage ?>" class="gregistry_img" /></a>
	<p class="product"><a href="index.php?product=<?= $_ITEM->Prod->Code ?>&ajax=true" class="iframe"><?= _xls_truncate($_ITEM->Prod->Name , 50) ?></a>

### index.tpl.php

Add the following lines after your include for jquery.min.js in the <head> section:

	<script type="text/javascript" src="assets/js/fancybox/jquery.fancybox-1.3.4.js"></script>	
	<script type="text/javascript" src="assets/js/fancybox/jquery.easing-1.4.pack.js"></script>	
	<link rel="stylesheet" href="assets/js/fancybox/jquery.fancybox-1.3.4.css" type="text/css" media="screen" />


### assets/js/webstore.js (Note the /assets folder, not your /templates folder)

Add the following line within the $(document).ready function:

	$("a.iframe").fancybox();



# THE FOLLOWING CHANGES ARE FROM 2.1.0 TO 2.1.3


### cart.tpl.php

<b>Change the line</b>
	
	<div style="position: relative; top: -53px;">

<b>To</b>

	<div class="receipt_checkout_continue rounded-bottom">
 
 
### myaccount.tpl.php

<b>Change the line</b>


    <p class="right" style="margin: -2px 15px 0 0;><a href="index.php?customer_register"><img src="<?= templateNamed('css/images/btn_edit.png') ?>" onclick="document.location.href='index.php?customer_register'" alt="<?php _xt('Edit') ?>"/></a></p>

<b>To</b>

    <p class="right" style="margin: -2px 15px 0 0;"><a href="index.php?customer_register"><img src="<?= templateNamed('css/images/btn_edit.png') ?>" onclick="document.location.href='index.php?customer_register'" alt="<?php _xt('Edit') ?>"/></a></p>

     
### index.tpl.php

<b>Change the line</b>

    <meta name="Generator" content="Xilva Lightspeed Webstore <?= _xls_version(); ?>" />

<b>To</b>

    <meta name="Generator" content="LightSpeed Webstore <?= _xls_version(); ?>" />

    
### product_detail.tpl.php

<b>Change the line</b>

        <p><?php $this->lblDescription->Render() ; ?></p>

<b>To</b>

        <div class="description"><?php $this->lblDescription->Render() ; ?></div>   
 
### search_advanced.tpl.php

<b>Change the line</b>

	sold #eee

<b>To</b>

	solid #eee    


### css/webstore.css

<b>Add</b>

	.product_details .description {
	border:1px solid #555;
	margin:20px 0;       
	padding:15px;       
	}


## THE FOLLOWING CHANGES ARE FROM 2.1.3 TO 2.1.5

All changes in this version are to use the Translator properly for any foreign language translation.
If this is not necessary for your store, you may choose to skip these changes as they are not
critical for English-only stores.

### /templates/(your template)/search_advanced.tpl.php

<b>Change the line</b>

	<h1>Advanced Search</h1>
	
<b>To</b>

	<h1><?php _xt('Advanced Search') ?></h1>

### /templates/(yourtemplate)/promocode.tpl.php

<b>Change the line</b>

	<dd><?php $this->txtPromoCode->Render() ?>&nbsp;<?php $this->btnPromoVerify->Render('Text=Apply Promo Code') ?></dd>
	
<b>To</b>

	<dd><?php $this->txtPromoCode->Render() ?>&nbsp;<?php $this->btnPromoVerify->Render('Text='._sp("Apply Promo Code")) ?></dd>

### /templates/(yourtemplate)/customer_register.tpl.php

<b>Change the line</b>

	<dt><label for="Email"><span class="red">*</span> Email</label></dt>
	
<b>To</b>

	<dt><label for="Email"><span class="red">*</span> <?php _xt("Email"); ?></label></dt>

<b>Change the line</b>

	<dt><label for="Confirm Email"><span class="red">*</span> Confirm Email</label></dt>
	
<b>To</b>

	<dt><label for="Confirm Email"><span class="red">*</span> <?php _xt("Confirm Email"); ?></label></dt>

<b>Change the line</b>

	<dt><label for="Password"><span class="red">*</span> Password</label></dt>
	
<b>To</b>

	<dt><label for="Password"><span class="red">*</span> <?php _xt("Password"); ?></label></dt>

<b>Change the line</b>

	<dt><label for="cPassword"><span class="red">*</span> Confirm Password</label></dt>
	
<b>To</b>

	<dt><label for="cPassword"><span class="red">*</span> <?php _xt("Confirm Password"); ?></label></dt>

### /templates/(yourtemplate)/checkout_verify.tpl.php


<b>Change the line</b>

	class="opt"><?php printf(_sp("I hereby agree to the <a href=\"%s\" target=\"_new\">Terms and Conditions</a> of shopping with %s") , _xls_site_dir() . "/index.php?cpage=tc" , _xls_get_conf('STORE_NAME' , $_SERVER['HTTP_HOST']) ); ?>

<b>To</b>

	class="opt"><?php printf(_sp("I hereby agree to the")." <a href=\"%s\" target=\"_new\">"._sp("Terms and Conditions")."</a> "._sp("of shopping with")." %s" , _xls_site_dir() . "/index.php?cpage=tc" , _xls_get_conf('STORE_NAME' , $_SERVER['HTTP_HOST']) ); ?>


## Optional Changes

If you are translating terms or verbiage on Web Store, whether it be to a different phrase or another language, all template files need to be modified. The modification would be the same for all templates, simply replace all occurrences of the _p function with the _xt function. If you are logged in via ssh to your web server, you can use tools built into the operating system to find and replace any occurrences of _p( with _xt( . If you are using a text editing utility like Textwrangler, BBEdit, Coda or Dreamweaver, you would need to open all files within your current template folder, and do a find and replace on all files with the same terms.