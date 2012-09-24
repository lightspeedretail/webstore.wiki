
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


##email_header.tpl.php


##email_order_notification.tpl.php


##email_order_notification_owner.tpl.php


##gift_search_item.tpl.php


##index.tpl.php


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

