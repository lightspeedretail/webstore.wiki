
#Upgrading Web Store 2.1.7 templates to 2.5

This guide details the changes that were made from the Basic, Deluxe and Framework templates from version 2.1.7 to 2.5. This guide is useful for those who wish to upgrade their existing templates with the new version.

Please note that we strongly recommend looking at the new Brooklyn template in 2.5, and consider applying your customizations to that template set as an alternative to these upgrades. The new Brooklyn template fully scales with iPad and smartphones, making shopping on those devices much easier than the older templates. Even with the changes listed below, mobile functionality is not guaranteed, and these older templates may be discontinued on future versions.

If you received messages during your upgrade process that manual template files needed to be changed, use this guide to apply the necessary changes. Depending on how customized your templates are, not all of the lines listed here may still be applicable to your situation. Certain files, especially index.tpl.php, may be easier to start fresh from the 2.5.0 DMG instead of applying these changes manually. You will need to evaluate your own needs on a case by case basis.

##File Guide

##cart_item.tpl.php

Change

	<?= _xls_truncate($_ITEM->Prod->Name, 63) ?>

to

	<?= _xls_truncate($_ITEM->Description, 63) ?>



##checkout.tpl.php

Change

	<?php $this->pnlCustomer->Render(); ?>

    <?php $this->pnlBillingAdde->Render(); ?>

to

	<?php $this->pnlCustomer->Render(); ?>
    <?php $this->PasswordControlWrapper->Render(); ?>
    <?php $this->pnlBillingAdde->Render(); ?>


Change

	<?php $this->pnlShipping->Render(); ?>

to

	<div class="left">
	<?php $this->pnlShipping->Render(); ?>
	</div>
	<div class="left shippingbutton">
		<?php
	if(isset($this->butCalcShipping) && ($this->butCalcShipping->Visible))
		$this->butCalcShipping->Render()
	?>
	</div>

Change

	<?php $this->pnlVerify->Render(); ?>

to

	<?php $this->pnlVerify->Render(); ?>

    <?php $this->LoadActionProxy->Render(); ?>


##checkout_reg_account_info.tpl.php

Change

	<legend><?php _xt('Account Information') ?></legend>
to

	<legend><?php _xt('Customer Contact') ?></legend>


Change

	<div class="left margin clear">
    			<dl>
    				<dt><label for="Email"><span class="red">*</span> <span class="red">*</span><?php _xt("Email"); ?></label></dt>
    				<dd><?php $this->txtCREmail->RenderWithError() ?></dd>
    			</dl>
    		</div>

to

   	<div class="left margin clear">
			<dl>
				<dt><label for="Email"><span class="red">*</span> <?php _xt("Email"); ?></label></dt>
				<dd><?php $this->txtCREmail->RenderWithError() ?></dd>
			</dl>
		</div>
		<?php if (!$this->isLoggedIn()) { ?>
		<div class="left margin clear">
			<dl>
				<dt><label for="EmailConfirm"><span class="red">*</span> <?php _xt("Email (Confirm)"); ?></label></dt>
				<dd><?php $this->txtCRConfEmail->RenderWithError() ?></dd>
			</dl>
		</div>
		<? } ?>


##checkout_verify.tpl.php

Change

		<fieldset style="display: block; float: left;">
    		<legend><?php _xt('Submit your order') ?></legend>

    		<div class="block margin">
    			<dl>
    				<dt><label for="Name"><?php $this->lblVerifyImage->Render(); ?></label></dt>
    			</dl>
    		</div>

    		<div class="block margin">
    			<dl class="left">
    				<dt><label for="Verify"><?php _xt("Enter the text from the above image"); ?></label></dt>
    				<dd><?php $this->txtCRVerify->Text=""; $this->txtCRVerify->RenderWithError() ?></dd>
    			</dl>
    		</div>

to

	<fieldset>
		<legend><?php _xt('Submit your order') ?> <?php
            if ($this->CaptchaControl->Wait)
                 $this->CaptchaControl->Wait->Render();
        ?></legend>

	<?	if (_xls_show_captcha('checkout')) { ?>
			<div class="block margin">
				<dl>
					<dt><label for="Name"><?php $this->lblVerifyImage->Render(); ?></label></dt>
				</dl>
			</div>

			<div class="block margin">
				<dl class="left">
					<dd><?php $this->txtCRVerify->RenderWithError(); ?></dd>
				</dl>
			</div>
	<? } ?>


Change

					<dd><?php $this->chkAgree->Render(); ?><label for="cConfirm"
           class="opt"><?php printf(_sp("I hereby agree to the")." <a href=\"%s\" target=\"_new\">"._sp("Terms and Conditions")."</a> "._sp("of shopping with")." %s" , _xls_site_dir() . "/index.php?cpage=tc" , _xls_get_conf('STORE_NAME' , $_SERVER['HTTP_HOST']) ); ?>

to

	<dd><?php $this->chkAgree->Render(); ?><label for="cConfirm"
           class="opt"><?php printf(_sp("I hereby agree to the")." <a href=\"%s\" target=\"_new\">"._sp("Terms and Conditions")."</a> "._sp("of shopping with")." %s" , _xls_site_url("terms-and-conditions") , _xls_get_conf('STORE_NAME' , $_SERVER['HTTP_HOST']) ); ?>



##contact_us.tpl.php

Change

		<p><?php $this->lblVerifyImage->Render(); ?> <br style="clear:both;"/></p>

		<p><label for="Verify"><?php _xt("Enter the image from the above text"); ?></label></p>
				<?php $this->txtVerify->RenderWithError() ?>

to

		<?	if (_xls_show_captcha('contactus')) { ?>
			<div class="block margin">
				<dl>
					<dt><label for="Name"><?php $this->lblVerifyImage->Render(); ?></label></dt>
				</dl>
			</div>

			<div class="block margin">
				<dl class="left">
					<dd><?php $this->txtCRVerify->RenderWithError(); ?></dd>
				</dl>
			</div>
		<? } ?>

##crumbtrail.tpl.php

Change

	<a href="index.php"><img src="<?php echo templateNamed('css'); ?>/images/breadcrumbs_home.png"	style="display: block; float: left; margin: 0 10px 0 12px;"></a>

to

	<a href="<?php echo _xls_site_url(); ?>"><img src="<?php echo templateNamed('css'); ?>/images/breadcrumbs_home.png"	style="display: block; float: left; margin: 0 10px 0 12px;"></a>


Change

				<li>
    				<a <?php if(isset($crumb['link'])): ?>
    						href="<?= $crumb['link']; ?>"
    					<?php elseif(isset($crumb['key'])): ?>
    						href="index.php?<?= $crumb['key']; ?>"
    					<?php else: ?>
    						href="#"<?php endif; ?>
    						title="<?= $crumb['name']; ?>"
    					<?php if(isset($crumb['pxy'])): ?>
    						<?= $crumb['pxy'] ; ?>
    					<?php endif; ?>  >

    					<?= _xls_truncate($crumb['name'], 45, "...", true); ?>
to

			<li>
				<a href="<?= _xls_site_url($crumb['link']); ?>" title="<?= $crumb['name']; ?>" >
					<?= _xls_truncate($crumb['name'], 45, "...", true); ?>





##customer_register.tpl.php

	Due to the quantity of changes, this file should be replaced with a new customer_register.tpl.php


##email_cart.tpl.php

	The original file was blank, replace with new email_cart.tpl.php


##email_footer.tpl.php

Change

	<p style="display: block; float: left; margin: 8px 0 0 15px; color: #fff;"><a href="mailto:<?= _xls_get_conf('ADMIN_EMAIL'); ?>"><?= _xls_get_conf('ADMIN_EMAIL'); ?></a></p>

to

	<p style="display: block; float: left; margin: 8px 0 0 15px; color: #fff;"><a href="mailto:<?= _xls_get_conf('EMAIL_FROM'); ?>"><?= _xls_get_conf('EMAIL_FROM'); ?></a></p>


##email_gift_registry.tpl.php

Change

	<?= _xls_site_dir() . "/index.php?xlspg=gift_search_detail&gift_token=" . $gift->GiftCode ?><br/><br/>

to

	<?= _xls_site_url("gift_search_detail/pg") . "?gift_token=" . $gift->GiftCode ?><br/><br/>

##email_header.tpl.php

Change

	<base href="<?= _xls_site_dir(false);?>/"/>

to

	<base href="<?= _xls_site_url();?>"/>


Change

	table {
    font-size: 12px;
    }

to

	table {
    font-size: 12px;
    border: 0px;
    width: 750px;
    margin: 0 auto;

    }

    tbody {
    background-color: #E9EBEA;
    }

    .graphicheader {
    height: 100px;
    text-align: left;
    width=750px;
    background-color: #ffffff;
    }

    #cartitems table {
    	width: 730px;
    	margin-top: 10px;
    	margin-bottom: 20px;

    }

    #cartitems th {
    background: none repeat scroll 0 0 #000000;
    color: #FFFFFF;
    font-weight: bold;
    padding-left: 2px;
    text-align: left;
    }

    #cartitems .summary {
    text-align:right;
    font-weight: bold;
    }


    #cartitems .rightprice {
    text-align:right;
    }

    #cartitems .shipping {
    vertical-align: top;
    text-align: left;
    }


Change

	<table border="0" width="780px" style="margin: 0 auto; background: #E9EBEA;">
      <tbody>
        <tr>
          <th style="height: 105px; text-align: left;" width="780px" background="<?= templateNamed('images/email_header_bg.png') ?>">
          <a href="index.php">

to

	<table>
        <tr>
          <th class="graphicheader">
          <a href="/">

##email_order_notification.tpl.php

Change

	 </tr>
        <tr>
         <td style="padding:15px;" width="780px">


to

	    </tr>
     </table>
    <table>
      <tbody>
        <tr>
         <td style="padding:15px;" width="750px">


##email_order_notification_owner.tpl.php

Change

	<a href="<?= _xls_site_dir() . "/index.php?xlspg=order_track&getuid=" . $cart->Linkid;  ?>"><?= _xls_site_dir() . "/index.php?xlspg=order_track&getuid=" . $cart->Linkid;  ?></a><br/><br/>

to

	<a href="<?= _xls_site_dir() . "/order-track/pg?getuid=" . $cart->Linkid;  ?>"><?= _xls_site_dir() . "/order-track/pg?getuid=" . $cart->Linkid;  ?></a><br/><br/>

##gift_search_item.tpl.php

Change

	<p class="title"><a href="index.php?xlspg=gift_search_detail&gift_code=<?= $_ITEM->GiftCode ?>" alt="<?php _xt('View') ?>"><?= $_ITEM->RegistryName ?></a></p>

to

	<p class="title"><a href="<? echo _xls_site_url("/gift-search-detail/pg"); ?>?gift_code=<?= $_ITEM->GiftCode ?>" alt="<?php _xt('View') ?>"><?= $_ITEM->RegistryName ?></a></p>

##index.tpl.php

Change

		<?php
    		$meta_desc = _xls_stack_pop('xls_meta_desc');

    		if($meta_desc){
    	?>
    		<meta name="description" content="<?= $meta_desc; ?>">
    	<?php
    		}
    	?><?php
    		$meta_keywords = _xls_stack_pop('xls_meta_keywords');

    		if($meta_keywords){
    	?>
    		<meta name="keywords" content="<?= $meta_keywords; ?>">
    	<?php
    		}
    	?><?php
    		$redirect = _xls_stack_pop('xls_meta_redirect');

    		if($redirect && isset($redirect['url']) && isset($redirect['delay'])){
    	?>
    		<meta http-equiv="refresh" content="<?= $redirect['delay']; ?>;URL=<?= $redirect['url']; ?>"/>
    	<?php
    		}
    	?>

to

	<?php
		$redirect = _xls_stack_pop('xls_meta_redirect');
		if($redirect && isset($redirect['url']) && isset($redirect['delay']))
		echo '<meta http-equiv="refresh" content="'.$redirect['delay'].';URL='.$redirect['url'].'"/>';
	?>

Change

	<?php global $strPageTitle; ?>
	<?php if (isset($strPageTitle)): ?>
			<title><?=  _xls_get_conf('STORE_NAME', _sp('Shopping cart'));   ?> : <?php _xt($strPageTitle); ?></title>
	<?php endif; ?>

to

	<title><?php echo _xls_stack_get('xls_page_title'); ?></title>
	<link rel="canonical" href="<?php echo _xls_stack_pop('xls_canonical_url'); ?>" />

	<meta name="description" content="<?php echo _xls_stack_get('xls_meta_desc'); ?>">
	<meta property="og:title" content="<?php echo _xls_stack_pop('xls_page_title'); ?>" />
	<meta property="og:description" content="<?php echo _xls_stack_pop('xls_meta_desc'); ?>" />
	<meta property="og:image" content="<?php echo _xls_stack_pop('xls_meta_image'); ?>" />

	<meta name="google-site-verification" content="<?php echo _xls_get_conf('GOOGLE_VERIFY'); ?>" />


Change

	<!--[if lte IE 7]>
	<link rel="stylesheet" type="text/css" href="<?= templateNamed('css') ; ?>/ie7.css" />
	<![endif]-->

	<!--[if lt IE 7]>
	<link rel="stylesheet" type="text/css" href="<?= templateNamed('css') ; ?>/ie6.css" />
	<![endif]-->

to

	<!--[if IE]>
	<link rel="stylesheet" type="text/css" href="<?= templateNamed('css') ; ?>/ie.css" />
	<![endif]-->


Change

	<?php $this->RenderBegin(); ?>

to

	<?php $this->RenderBegin(); ?>
   	<?php $this->lblSharingHeader->Render(); ?>

Change

	<div class="right"><a href="#" <?php $this->pxyLoginLogout->RenderAsEvents() ?>class="loginbox"><?php _xt("Login"); ?></a> &nbsp;|&nbsp; <a href="index.php?xlspg=customer_register"><?php _xt("Register"); ?></a></div>

to

	<div class="right"><a href="#" <?php $this->pxyLoginLogout->RenderAsEvents() ?>class="loginbox"><?php _xt("Login"); ?></a> &nbsp;|&nbsp; <a href="<? echo _xls_site_url('customer-register/pg'); ?>"><?php _xt("Register"); ?></a></div>

Change

	<div class="text"><div style="margin: 0 105px 0 0; display: block; float: left;"><a href="index.php?xlspg=myaccount"><?= _xt("My Account"); ?></a></div> <?php $this->lblLogout->Render(); ?></div>

to

	<div class="text"><div style="margin: 0 105px 0 0; display: block; float: left;"><a href="<? echo _xls_site_url('myaccount/pg'); ?>"><?= _xt("My Account"); ?></a></div> <?php $this->lblLogout->Render(); ?></div>


Change

	<a href="index.php">
		<img src="<?php
		 $img =  _xls_get_conf('HEADER_IMAGE' ,  false );

		 if(!$img)
		  $img = templateNamed('images') . '/webstore_installation.png';
		 else{
		  $img = _xls_get_url_resource($img);
		 }
		 echo $img;
		 ?>" />
	</a>

to

	<a href="<?php echo _xls_site_url(); ?>">
		<img src="<? echo _xls_site_url(_xls_get_conf('HEADER_IMAGE' ,  false )); ?>" />
	</a>


Change

	<?php $this->menuPnl->Render() ?>

    		<div id="nav" class="rounded">
    			<ul>
    				<li id="products"><a href="index.php" style="border-left: none;"></a></li>
    				<li id="newProducts"><a href="<?= _xls_custom_page_url('new') ?>"><?php _xt('New Products'); ?></a></li>
    				<li id="topProducts"><a href="<?= _xls_custom_page_url('top') ?>"><?php _xt('Top Products'); ?></a></li>
    				<li id="promotions"><a href="<?= _xls_custom_page_url('promo') ?>"><?php _xt('Promotions'); ?></a></li>
    				<li id="contact"><a href="index.php?xlspg=contact_us"><?php _xt('Contact'); ?></a></li>
    				<li id="search"><?php $this->searchPnl->Render(); ?></li>
    			</ul>
    		</div>

to

	<?php $this->menuPnl->Render(); ?>

		<div id="nav" class="rounded-top">
			<?php
			echo '<a class="productmenu" href="'._xls_site_url().'"><span class="innertab">&nbsp;</span></a>'; //will be covered up by products menu
				foreach ($this->arrTopTabs as $arrTab)
					echo '<a class="tab'.count($this->arrTopTabs).'" href="'.$arrTab->Link.'"><span class="innertab">'.$arrTab->Title.'</span></a>';
			?>
			<div id="searchentry"><?php $this->searchPnl->Render(); ?></div>
		</div>

Change

	<noscript>
    	<h1>
    	<?php  _xt('This store requires you to have Java-Script enabled in your browser.'); ?>
    	</h1>
    	</noscript>

to (note added FlashMessage line and removed H1)

	<?php $this->ctlFlashMessages->Render(); ?>
    	<noscript>
    	<?php  _xt('This store requires you to have Java-Script enabled in your browser.'); ?>
    	</noscript>


Change

		<div class="right">
    					<a href="<?= _xls_custom_page_url('about') ?>"><?php _xt('About Us'); ?></a>
    					| <a href="<?= _xls_custom_page_url('tc') ?>"><?php _xt('Terms & Conditions'); ?></a>
    					| <a href="<?= _xls_custom_page_url('privacy') ?>"><?php _xt('Privacy Policy'); ?></a>
    					| <a href="index.php?xlspg=sitemap"><?php _xt('Sitemap'); ?></a>
    			</div>
    	</div>


    	<!-- place google analytics here -->

to

	<div class="right">
    			<?php
    				foreach ($this->arrBottomTabs as $arrTab)
    					echo '<a href="'.$arrTab->Link.'">'._sp($arrTab->Title).'</a> |';
    				?><a href="sitemap/pg"><?php _xt('Sitemap'); ?></a>
    			</div>
    	</div>


    	<?php $this->lblGoogleAnalytics->Render(); ?>

Remove (will be replaced later in file)

	<?php $this->RenderEnd(); ?>


Change

	<?php if(_xls_get_conf('DEBUG_TEMPLATE' , false)):  ?>

to

	<?php if (_xls_get_conf('DEBUG_TEMPLATE', 0) == 1):  ?>

Change

	<?php endif; ?>
    	</body>
    </html>

to

	<?php endif; ?>

    <?php $this->lblSharingFooter->Render(); ?>
    <?php $this->RenderEnd(); ?>
    </html>

##login_box.tpl.php

Change

	<h1>Login <a href="index.php?xlspg=customer_register" style="font-size: 14px;"><?php _xt('Create an Account') ?></a></h1>

to

	<h1>Login <a href="customer-register/pg" style="font-size: 14px;"><?php _xt('Create an Account') ?></a></h1>


##menu.tpl.php

Change

	echo "<img src=\"" . templateNamed('css')  . "/images/arrow-right.gif\" class=\"arrow\" alt=\"Submenu\" /></a><ul>\n";

to

	echo "<img src=\"" . templateNamed('css')  . "/images/arrow-right.gif\" class=\"arrow\" /></a><ul>\n";


Change

	?>

    		<div id="nav_products">

to

	function print_families(){

    	$strLabel=_xls_get_conf('ENABLE_FAMILIES_MENU_LABEL' , 'By Manufacturer');
    	echo '<li><a href="#">'.$strLabel;
    	echo '<img src="'.templateNamed('css').'/images/arrow-right.gif" class="arrow" style="margin: 1px 0 0 10px;" alt="'.$strLabel.'" /></a>';
    	echo '<ul>';
    	$families= Family::LoadAll(QQ::Clause(QQ::OrderBy(QQN::Family()->Family)));
    	foreach($families as $family) {
    		echo '<li><a href="'.$family->RequestUrl.'/f/">'.$family->Family.'</a></li>';
    	}
    	echo '</ul></li>';

    }
    ?>

    		<div id="nav_products">


Change

	<li><a href="javascript:{}"><?php _xt('Products'); ?></a>
    					<ul>

to

	<li><a href="javascript:{}"><?php _xt('Products'); ?></a>
					<ul>
						<?php if(_xls_get_conf('ENABLE_FAMILIES', 0)==2)
							print_families();
						?>


Change

	<?php if(_xls_get_conf('ENABLE_FAMILIES', 1)): ?>
    							<li>
    								<a href="#"><?php _xt('By Manufacturer'); ?><img src="<?php echo templateNamed('css'); ?>/images/arrow-right.gif" class="arrow" style="margin: 1px 0 0 10px;" alt="Submenu" /></a>
    								<ul>
    									<?php $families = Family::LoadAll();?>
    									<?php foreach($families as $family): ?>
    										<li><a href="index.php?family=<?= urlencode($family->Family) ?>"><?= $family->Family ?></a></li>
    									<?php endforeach; ?>
    								</ul>
    							</li>
    						<?php endif; ?>

to

	<?php if(_xls_get_conf('ENABLE_FAMILIES', 0)==1)
    							print_families();
    						?>


##minicart.tpl.php

Change

	<div style="height: 113px; width: 128px; margin: 50px auto 0 auto; padding: 45px 20px 0 12px; text-align: center; color: #666;"><?php _xt("Drag Selections Here"); ?></div>

to

	<div style="height: 113px; width: 128px; margin: 50px auto 0 auto; padding: 45px 20px 0 12px; text-align: center; color: #666;"><?php _xt($this->strEmptyCartMessage); ?></div>

Change

	<a href="index.php?xlspg=cart" class="review rounded"><?php _xt("Edit Cart"); ?></a>
    <a href="index.php?xlspg=checkout" class="gocheckout rounded"><?php _xt("Check Out"); ?></a>

to

	<a href="cart/pg" class="review rounded"><?php _xt("Edit Cart"); ?></a>
	<a href="<? echo _xls_site_url("checkout/pg");?>" class="gocheckout rounded"><?php _xt("Check Out"); ?></a>


##minigift.tpl.php

Change

	<p style="margin-left:20px;"><A HREF="index.php?xlspg=gift_registry"><?php _xt("Gift Management"); ?></A></p>

to

	<p style="margin-left:20px;"><A HREF="<?php echo _xls_site_url("gift-registry/pg"); ?>"><?php _xt("Gift Management"); ?></A></p>

Change

	<p style="margin-left:20px;"><A HREF="index.php?xlspg=gift_list"><?php _xt("Gift List"); ?></A></p>

to

	<p style="margin-left:20px;"><A HREF="<?php echo _xls_site_url("gift-list/pg"); ?>"><?php _xt("Gift List"); ?></A></p>


Change

	<p style="margin-left:20px;"><A HREF="index.php?xlspg=gift_search"><?php _xt("Search"); ?></A></p>

to

	<p style="margin-left:20px;"><a ref="<?php echo _xls_site_url("gift-search/pg"); ?>"><?php _xt("Search"); ?></A></p>



##myaccount.tpl.php

Change

	<p class="right" style="margin: -2px 15px 0 0;"><a href="index.php?customer_register"><img src="<?= templateNamed('css/images/btn_edit.png') ?>" onclick="document.location.href='index.php?customer_register'" alt="<?php _xt('Edit') ?>"/></a></p>

to

	<p class="right" style="margin: -2px 15px 0 0;"><a href="customer-register/pg"><img src="<?= templateNamed('css/images/btn_edit.png') ?>" onclick="document.location.href='<?= _xls_site_url("customer-register/pg") ?>'" alt="<?php _xt('Edit') ?>"/></a></p>

Change

	<td><a href="index.php?xlspg=order_track&getuid=<?php _xt($order->Linkid); ?>"><?php _xt($order->IdStr);?></a></td>

to

	<td><a href="order_track/pg?getuid=<?php _xt($order->Linkid); ?>"><?php _xt($order->IdStr);?></a></td>

Change

	<a href="index.php?xlspg=gift_registry&registry_id=<?=  $registry->Rowid  ?>"><?=  $registry->RegistryName  ?></a><br/>

to

	<a href="<?php echo _xls_site_url("gift-registry/pg"); ?>"><?php _xt('Click here') ?></a> to create a wish list.

Change

	<a href="index.php?xlspg=sro_track&dosearch=&zipcode=<?= $repair->Zipcode ?>&orderid=<?= $repair->LsId ?>"><?=  $repair->LsId  ?></a><br/>

to

	<a href="<?= _xls_site_url("sro-track/pg") ?>?dosearch=true&emailphone=<?= $repair->CustomerEmailPhone ?>&orderid=<?= $repair->LsId ?>"><?=  $repair->LsId  ?></a><br/>


##offline.tpl.php

Change

	<h2><?php _xt("Feel free to contact us at"); ?> <strong><?= _xls_get_conf('STORE_PHONE') ?></strong> <?php _xt("or by email at"); ?>  <a href="mailto:<?= _xls_get_conf('ADMIN_EMAIL'); ?>"><?= _xls_get_conf('ADMIN_EMAIL'); ?></a></h2>


to

	<h2><?php _xt("Feel free to contact us at"); ?> <strong><?= _xls_get_conf('STORE_PHONE') ?></strong> <?php _xt("or by email at"); ?>  <a href="mailto:<?= _xls_get_conf('EMAIL_FROM'); ?>"><?= _xls_get_conf('EMAIL_FROM'); ?></a></h2>


##order_list.tpl.php

Change

	<a href="index.php?xlspg=order_track&getuid=<?php _xt($_ITEM->Linkid); ?>"><?php _xt("View"); ?></a>

to

	<a href="<?php echo _xls_site_url("order-track/pg"); ?>?getuid=<?php echo $_ITEM->Linkid; ?>"><?php _xt("View"); ?></a>


Change

	 _xt('<br style="clear:both;"/>', false);

to

	echo '<br style="clear:both;"/>';


##order_view.tpl.php

Change

	<?php _xt('Status') ?>: <?php $this->lblOrderStatus->Render() ?>

to

	<?php _xt('Status') ?>: <?php $this->lblOrderStatus->Render() ?><br />
	<?php _xt('Payment Transaction #') ?>: <?php $this->lblOrderPaymentData->Render() ?>


Change

	<br style="clear:both"/>
    <?php endif; ?>

to

	<br style="clear:both"/>
    <?php $this->lblConversionCode->Render(); ?>
    <?php endif; ?>

##product_detail.tpl.php

Change

	<div class="product_details border rounded" style="display: block; float: left;">

to

	<div class="product_details border rounded">

Change

	<h1><?php $this->lblTitle->Render(); ?></h1>
	<h2><?= $this->prod->Code ?><!-- <?= $this->prod->Rowid ?>--></h2>

to

	<h1><?php $this->lblTitle->Render(); ?></h1>
	<?php if(_xls_get_conf('SHOW_TEMPLATE_CODE' , 1)): ?>
	 <h2><?= $this->prod->Code ?></h2>
	<?php endif; ?>

##product_detail_additional_images.tpl.php

Change

	<a href="#" <?php $_CONTROL->Form->pxyEnlarge->RenderAsEvents($img->Rowid) ?>><img src="<?= Images::GetUrl($img->Rowid , Images::SMALL); ?>" alt="" class="" style="<?php echo "height: "._xls_get_conf("MINI_IMAGE_WIDTH")."px; width: "._xls_get_conf("MINI_IMAGE_HEIGHT")."px;" ?>"/></a>

to

	<a href="#" <?php $_CONTROL->Form->pxyEnlarge->RenderAsEvents($img->Rowid) ?>><img src="<?= Images::GetImageLink($img->Rowid , Images::SMALL); ?>" alt="" class="" style="<?php echo "height: "._xls_get_conf("MINI_IMAGE_WIDTH")."px; width: "._xls_get_conf("MINI_IMAGE_HEIGHT")."px;" ?>"/></a>



##product_list.tpl.php

Change

	<?php if(isset($this->category) && $this->category->ImageExist): ?>
    	<div style="float:left; display:inline;">
    	<img src="<?= $this->category->ListingImage; ?>" />
    	</div>
    <?php elseif(isset($this->image) && $this->image): ?>
    	<div style="float:left; display:inline;">
    	<img src="<?= $this->image; ?>" />
    	</div>
    <?php endif; ?>

to

	<?php if( _xls_get_conf('ENABLE_CATEGORY_IMAGE',0) && isset($this->category) && $this->category->ImageExist): ?>
    	<div style="float:left; display:inline;">
    	<img src="<?= $this->category->CategoryImage; ?>" />
    	</div>
    <?php endif; ?>

Change

	<?php endif; ?>
    <br style="clear:both"/>

    </div>
    <br style="clear:both"/>
    <div id="main_panel" class="rounded">

            <?php $this->dtrProducts->Render(); ?>

            <br style="clear:both"/>


    </div>


to (note first two lines are flipped)

	<br style="clear:both"/>
    <?php endif; ?>
    <h1><?php echo _xls_stack_get('override_category') != '' ? _xls_stack_pop('override_category') : $this->category->Name; ?></h1>
    </div>

    <?php if ($this->dtrProducts->TotalItemCount>0) : ?>
    	<div id="main_panel" class="rounded">
        <?php $this->dtrProducts->Render(); ?>
        <br style="clear:both"/>
    	</div>
    <?php endif; ?>

##product_list_item.tpl.php

Change (this is basically the whole file)

	<div class="product_cell">

	<h2><a href="<?php _xt($_ITEM->Link); ?>"><?= _xls_truncate(_sp($_ITEM->Name) , 50); ?></a></h2>

	<?php $_FORM->render_prod_drag_image($_ITEM) ?>

	<div class="product_cell_price rounded"><a href="<?php _xt($_ITEM->Link); ?>"><?= _xls_currency($_ITEM->Price); ?></a></div>
	<p> <!--<a href="<?php _xt($_ITEM->Link); ?>"><?php _xt($_ITEM->Code); ?></a --></p>

	</div>

to

	<div class="product_cell">

	<h2><a href="<?php echo $_ITEM->Link; ?>"><?= _xls_truncate(_sp($_ITEM->Name) , 50); ?></a></h2>

	<?php $_FORM->render_prod_drag_image($_ITEM) ?>
	<?php
	if(_xls_get_conf('ENABLE_SLASHED_PRICES' , 0)==2 &&
		$_ITEM->SellWeb != 0 &&
		$_ITEM->SellWeb < $_ITEM->Sell)
		echo '<div class="price_reg">'._sp("Regular Price").' : <strike>'.
			_xls_currency($_ITEM->Sell).'</strike></div>';
		else echo '<div class="price_reg">&nbsp;</div>';
		?>
	<div class="product_cell_price rounded"><a href="<?php echo $_ITEM->Link; ?>"><?= _xls_currency($_ITEM->Price); ?></a></div>
	<p> <!--<a href="<?php echo $_ITEM->Link; ?>"><?php echo $_ITEM->Code; ?></a --></p>

	</div>


##reg_billing_address.tpl.php

Change

	<legend><?php _xt("Billing Address") ?></legend>

to

	<legend><span class="red">*</span> <?php _xt("Billing Address") ?></legend>

Change

		<?php if(isset($this->chkSame) && ($this->chkSame->Visible)): ?>
    	<dl>
    	<dd style="margin-top: 20px;"><?php $this->chkSame->Render() ?></dd>
    	</dl>
    	</fieldset>
    	<?php endif; ?>

to

		<dl>
    	<dd style="margin-top: 20px;"><?php $this->chkSame->Render() ?></dd>
    	</dl>

    </fieldset>

##reg_shipping_address.tpl.php

Change

	<fieldset style="width:370px;" class="shipping">

to

	<fieldset class="shipping">

Change

	<?php  if(isset($this->txtCRShipFirstname)):   ?>

    		<div class="left margin">
    			<dl>
    				<dt><label for="First Name"><?php _xt("First Name") ?></label></dt>
    				<dd><?php $this->txtCRShipFirstname->RenderWithError(); ?></dd>
    			</dl>
    		</div>
    <?php  endif; ?>

    <?php  if(isset($this->txtCRShipLastname)):   ?>

    		<div class="left margin">
    			<dl class="left">
    				<dt><label for="Last Name"><?php _xt("Last Name") ?></label></dt>
    				<dd><?php $this->txtCRShipLastname->RenderWithError(); ?></dd>
    			</dl>
    		</div>
    <?php  endif; ?>

to

	<?php  if(isset($this->blnShowShippingNames)):   ?>
    		<div class="left margin">
    			<dl>
    				<dt><label for="First Name"><?php _xt("First Name") ?></label></dt>
    				<dd><?php $this->txtCRShipFirstname->RenderWithError(); ?></dd>
    			</dl>
    		</div>

    		<div class="left margin">
    			<dl class="left">
    				<dt><label for="Last Name"><?php _xt("Last Name") ?></label></dt>
    				<dd><?php $this->txtCRShipLastname->RenderWithError(); ?></dd>
    			</dl>
    		</div>
    <?php  endif; ?>


Change

	<dd><?php $this->txtCRShipZip->Render() ?></dd>

to

	<dd><?php $this->txtCRShipZip->RenderWithError() ?></dd>


Remove

		<?php if(isset($this->butCalcShipping) && ($this->butCalcShipping->Visible)): ?>
    	<dl>
    	<dd style="margin-top: 20px;"><?php $this->butCalcShipping->Render() ?></dd>
    	</dl>
    	</fieldset>
    	<?php endif; ?>

##sidebar.tpl.php

Change

	<h1 class="rounded" style="color: #111;" onclick="$('#<?= $pnl->ControlId ?>_container').slideToggle('slow');"><?= $name; ?></h1>

to

	<div class="clickbar rounded" style="color: #111;" onclick="$('#<?= $pnl->ControlId ?>_container').slideToggle('slow');"><?= $name; ?></div>


##sidebar_wishlist.tpl.php

Change

	<a href="index.php?xlspg=gift_registry"><strong><?php _xt('My Wish Lists'); ?></strong></a>

to

	<a href="<?= _xls_site_url("gift-registry/pg") ?>"><strong><?php _xt('My Wish Lists'); ?></strong></a>

Change

	<a href="index.php?xlspg=gift_search"><strong><?php _xt('Find Wish Lists'); ?></strong></a>

to

	<a href="<?= _xls_site_url("gift-search/pg") ?>"><strong><?php _xt('Find Wish Lists'); ?></strong></a>


##sro_list_item.tpl.php

Change

	 Status: <span class="<?= $this->sro_status_css($_ITEM->Status); ?>"><?php _xt($_ITEM->Status); ?></span><br/>
     <a href="#" <?php $this->pxySro->RenderAsEvents($_ITEM->Rowid); ?>><?php _xt("View"); ?><a/>

to

	Status: <?php _xt($_ITEM->Status); ?><br/>
   	<a href="<?php echo _xls_site_url('sro-track/pg?dosearch=true&orderid='.$_ITEM->LsId.'&emailphone='.$_ITEM->CustomerEmailPhone); ?>"><?php _xt("View"); ?></a>


Change

	_xt('<br style="clear:both;"/>', false);

to

	echo '<br style="clear:both;"/>';

##sro_view.tpl.php

Change

	<li class="medium left"><?= $repair->Family ?></li>
	<li class="large"><?= $repair->Description ?></li>
	<li class="medium"><?= $repair->PurchaseDate ?></li>
	<li class="medium"><?= $repair->SerialNumber ?></li>

to

	<li class="medium left"><?= $repair->Family ?>&nbsp;</li>
	<li class="large"><?= $repair->Description ?>&nbsp;</li>
	<li class="medium"><?= $repair->PurchaseDate ?>&nbsp;</li>
	<li class="medium"><?= $repair->SerialNumber ?></li>