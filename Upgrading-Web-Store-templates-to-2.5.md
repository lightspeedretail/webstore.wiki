
#Upgrading Web Store 2.1.7 templates to 2.5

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

Remove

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


##menu.tpl.php


##minicart.tpl.php


##minigift.tpl.php


##myaccount.tpl.php


##offline.tpl.php


##order_list.tpl.php


##order_track.tpl.php


##order_view.tpl.php


##product_detail.tpl.php


##product_detail_additional_images.tpl.php


##product_detail_lightbox.tpl.php


##product_list.tpl.php


##product_list_item.tpl.php


##reg_billing_address.tpl.php


##reg_shipping_address.tpl.php



##sidebar.tpl.php


##sidebar_wishlist.tpl.php


##sro_list.tpl.php


##sro_list_item.tpl.php


##sro_track.tpl.php


##sro_view.tpl.php

