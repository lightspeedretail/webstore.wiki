As part of the Web Store 3.2.9 release we have updated the styling for strikethrough pricing (formerly called _Slashed Pricing_).

If you are using a custom theme or copied theme with a custom product details page, you may wish to update your theme to take advantage of the new styling.

The strikethrough pricing feature will still work with a customized product details page, but unless the following changes are applied your theme will have the old styling.

Here's what it looks like with the old styling in Brooklyn2014:
![Strikethrough pricing 3.2.8](http://s10.postimg.org/nhnwiiyih/strikethrough_pricing_3_2_8.png)

Here's what it looks like with the new styling in Brooklyn2014:
![Strikethrough Pricing in 3.2.9](http://s27.postimg.org/bhbc0j9j7/strikethrough_pricing_3_2_9.png)

### Customized themes based on Brooklyn2014

To update the styling in your brooklyn2014 copy, add the following block to the start of `themes/brooklyn2014copy/views-cities3/product/index.php`:
```
<?php
Yii::app()->clientScript->registerScript(
	'instantiate Product',
	'$(document).ready(function () {
			var options =' . CJSON::encode(
				array(
					'afterAddCart' => CPropertyValue::ensureInteger(_xls_get_conf('AFTER_ADD_CART')),
					'editCartUrl' => Yii::app()->createUrl('/editcart'),
					'addToWishListUrl' => Yii::app()->createUrl('/wishlist/add'),
					'addToCartUrl' => Yii::app()->createUrl('/cart/AddToCart'),
					'isAddable' => $model->getIsAddable(),
					'isMaster' => $model->IsMaster,
					'id' => $model->id,
					'qty' => CHtml::activeId($model, 'intQty')
				)
			) . '
			product = new Product(options);
		});',
	CClientScript::POS_END
);
?>
```

Then replace the following block:

```
					<?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'FormattedPrice'),'class'=>'price'),$model->Price); ?>

					<?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'FormattedRegularPrice').'_wrap','class'=>'price_reg',
							'style'=>(!$model->SlashedPrice ? 'display:none' : '')),
							Yii::t('product', 'Regular Price').": ".
								CHtml::tag('span',array('id'=>CHtml::activeId($model,'FormattedRegularPrice'),
									'class'=>'price_slash'),$model->SlashedPrice));
					?>

					<?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'InventoryDisplay'),'class'=>'stock'),
						$model->InventoryDisplay); ?>

				</div>
				<?php
					if (_xls_get_conf('USE_SHORT_DESC'))
					{
						echo CHtml::tag('div',
							array('id'=>CHtml::activeId($model,'description_short'),'class'=>'description'),
							$model->WebShortDescription);
					}
				?>
				<?php if ($model->IsMaster): ?>
					<div class="row">
						<?php $this->widget('ext.wsmenu.wsmatrixselector', array(
								'form'=> $form,
								'model'=> $model
							)); //matrix chooser ?>
					</div>
				<?php endif; ?>
				<?php if (!_xls_get_conf('DISABLE_CART', false)): ?>
					<div class="row">
						<div class="span3 qty clearfix" <?= (_xls_get_conf('SHOW_QTY_ENTRY') ? '' : 'style="display:none;"'); ?>>
							<span>
								<?= $form->labelEx($model, 'intQty'); ?>
								<?= $form->textField(
									$model,
									'intQty',
									$htmlOptions = array('type' => 'number')
								);
								?>
							</span>
						</div>
						<div>
							<?php if ($model->getIsAddable() === true):?>
								<?php
									$matrixProduct = null;
									if($model->IsMaster === true)
									{
										$matrixProduct = 'js:{"product_size": $("#SelectSize option:selected").val(),
										"product_color": $("#SelectColor option:selected").val(),
										"id": ' . $model->id . ',
										"qty": $("#' . CHtml::activeId($model, 'intQty') . '").val() }';
									}
									else
									{
										$matrixProduct = array('id' => $model->id, 'qty' => 'js:$("#' . CHtml::activeId($model, 'intQty') . '").val()');
									}
								?>
								<?= CHtml::tag(
									'div', array(
									'class' => 'outer span5',
									'id' => 'addToCart',
									'onClick' => CHtml::ajax(
										array(
											'url' => array('cart/AddToCart'),
											//If we are viewing a matrix product, Add To Cart needs to pass selected options, otherwise just our model id
											'data' => $matrixProduct,
											'type' => 'POST',
											'dataType' => 'json',
											'success' => 'js:function(data){
															var afterAddCart = ' . CJSON::encode(CPropertyValue::ensureInteger(_xls_get_conf('AFTER_ADD_CART'))) . ';
															var editCartUrl = "' . Yii::app()->createUrl("/editcart") . '";
															if (data.action == "alert")
															{
																alert(data.errormsg);
															}
															else if (data.action == "success")
															{
																if (afterAddCart === 1)
																{
																	window.location.href = editCartUrl;
																}
																else
																{
																	 $("#shoppingcart").replaceWith(data.shoppingcart);
																	 $("#cartItemsTotal").text(data.totalItemCount);
																	 sleep(250, showModal);
																 }
															}
														}'
										)
									),
									), CHtml::link(Yii::t('product', 'Add to Cart'), '#')
								);?>
							<?php else: ?>
								<div class="outer span5" id="out-of-stock"><?= Yii::t('product', 'Out of stock')?></div>
							<?php endif; ?>

							<?php
								if (_xls_get_conf('ENABLE_WISH_LIST'))
								{
									echo CHtml::tag('div',array(
										'id'=>'addToWishList',
										'class'=>'wishlist span4',
										'onClick'=>CHtml::ajax(array(
											'url'=>array('wishlist/add'),
											'data'=>array('id'=>$model->id,
												'qty'=>'js:$("#'.CHtml::activeId($model,'intQty').'").val()',
												'size'=>'js:$("#SelectSize option:selected").val()',
												'color'=>'js:$("#SelectColor option:selected").val()'),
											'type'=>'POST',
											'success' => 'function(data) {
																	if (data=="multiple")
																	{
																		$("#WishitemShare").dialog("open");
																	}
																	else
																	{
																		alert(data);
																	}
																}'
										)),
									),CHtml::link(Yii::t('product', 'Add to Wish List'), '#'));
								}
							?>
```

With:
```

					<div id="<?= CHtml::activeId($model, 'FormattedPrice')?>" class="price">
						<?= $model->getFormattedSlashedPrice(); ?>
					</div>
					<?php
					/**
					 * Matrix products have their slashed prices displayed
					 * with the result of an AJAX request.
					 * @see wsmatrixselector.php
					 */
					if ($model->SlashedPrice === null)
					{
						$display = 'none';
					} else {
						$display = 'inline-block';
					}
					?>
					<div id="<?= CHtml::activeId($model, 'FormattedRegularPrice') . '_wrap' ?>"
					     class="price_reg"
					     style="display: <?= $display ?>"
						>
						<?= Yii::t('product', 'Reg')?>
						<span id="<?= CHtml::activeId($model, 'FormattedRegularPrice') ?>" class="price_slash">
							<?= $model->SlashedPrice ?>
						</span>
						<span class="price-savings">
							<?= Yii::t('product', 'You Save'); ?>
							<span id="<?= CHtml::activeId($model, 'FormattedSavingsAmount'); ?>">
								<?= $model->getFormattedSavingsAmount(); ?>
							</span>

							<span id="<?= CHtml::activeId($model, 'FormattedSavingsPercentage'); ?>">
								<?= $model->getFormattedSavingsPercentage(); ?>
							</span>
						</span>
					</div>
					<?=
						CHtml::tag(
							'div',
							array(
								'id' => CHtml::activeId(
									$model,
									'InventoryDisplay'
								),
								'class' => 'stock'
							),
							$model->InventoryDisplay
						);
					?>
				</div>
				<?php
				if (_xls_get_conf('USE_SHORT_DESC'))
				{
					echo CHtml::tag('div',
						array('id' => CHtml::activeId($model, 'description_short'), 'class' => 'description'),
						$model->WebShortDescription);
				}
				?>

				<?php if ($model->IsMaster): ?>
					<div class="row">
						<?php $this->widget('ext.wsmenu.wsmatrixselector', array(
							'form' => $form,
							'model'=> $model
						)); //matrix chooser ?>
					</div>
				<?php endif; ?>

				<?php if (!_xls_get_conf('DISABLE_CART', false)): ?>
					<div class="row">
						<div class="span3 qty" <?= (_xls_get_conf('SHOW_QTY_ENTRY') ? '' : 'style="display:none;"'); ?>>
							<?= $form->labelEx($model, 'intQty'); ?>
							<?=
							$form->textField(
								$model,
								'intQty',
								$htmlOptions = array('type' => 'number')
							);
							?>
						</div>
						<div>

							<?php if ($model->getIsAddable() === true):?>
								<div class="outer span5" id="addToCart">
									<a href="#"><?= Yii::t('product', 'Add to Cart') ?></a>
								</div>
							<?php else: ?>
								<div class="outer span5" id="out-of-stock">
									<?= Yii::t('product', 'Out of stock') ?>
								</div>
							<?php endif; ?>

							<?php if (_xls_get_conf('ENABLE_WISH_LIST')):?>
								<div class="wishlist span4" id="addToWishList">
									<a href="#"><?= Yii::t('product', 'Add to Wish List') ?></a>
								</div>
							<?php endif; ?>
```

And in `themes/brooklyn2014copy/models/brooklyn2014copyAdminForm.php` change:

```
protected $modalVersion = '1.0.2';
```

To

```
protected $modalVersion = '1.0.3';
```

In themes/brooklyn2014copy/css/_2014.css find the following block:

```
#product_details .outofstock {
    color: #AAA;
    float: left;
    height: 40px;
    margin-bottom: 10px;
    margin-right: 10px;
    padding-left: 10px;
    padding-right: 10px;
    padding-bottom: 10px;
    padding-top: 12px;
    text-align: center;
    text-transform: uppercase;
    background: #EEE;
    font-size: 1.1em;
}
```

And add this *after* it:

```

#product_details .price {
	font-size: 2.75rem;
	margin-top: 30px;
}

.currency-sign {
	vertical-align: top;
	font-size: 2rem;
}

.price_reg {
	font-size: 0.875rem;
	color: #4A4A4A;
	margin-top: 18px;
}

.price-savings {
	color: #989898;
	margin-left: 5px;
}

.brand {
	margin-top: 5px;
	margin-bottom: 0;
}
```

Find the following block:

```
    .product_cell img {
        max-width: 100%;
        height: auto;
        display: block;
        margin-left: auto;
        margin-right: auto;
        margin-top: 10px;
        max-height: 190px;
        padding-top: 7px;
    }
```

And add this rule after it:

```
	#product_details .price {
		line-height: normal;
	}
```

### Customized themes based on Brooklyn

To add the "You save" text to your brooklyn copy, replace the following block in `themes/brooklyncopy/views/product/index.php`:

```
	<div id="product_details">
		<div class="row-fluid">
	        <div class="span5 product_detail_image">
		        <div id="photos">
			        <?= $this->renderPartial('/product/_photos', array('model'=>$model), true); ?>
	            </div>
	            <div class="row-fluid">
		            <?php if(_xls_get_conf('SHOW_SHARING'))
			            echo $this->renderPartial('/site/_sharing_tools',array('product'=>$model),true); ?>
	            </div>
	        </div>

	        <div class="span7">
	            <div class="row productheader">
	                <h1 class="title"><?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'title')),$model->Title); ?></h1>
					<?php if(_xls_get_conf('SHOW_FAMILY') && isset($model->family)): ?>
						<h2 class="brand">By: <?= CHtml::link($model->family->family,$model->family->Link) ?></h2>
					<?php endif; ?>
		            <?php if (_xls_get_conf('SHOW_TEMPLATE_CODE', true)): ?>
	                    <h3 class="code"><?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'code')),$model->code); ?></h3>
	                <?php endif; ?>

		            <?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'FormattedPrice'),'class'=>'price'),$model->Price); ?>

		            <?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'FormattedRegularPrice').'_wrap','class'=>'price_reg',
							'style'=>(!$model->SlashedPrice ? 'display:none' : '')),
				            Yii::t('product', 'Regular Price').": ".
					            CHtml::tag('span',array('id'=>CHtml::activeId($model,'FormattedRegularPrice'),
						            'class'=>'price_slash'),$model->SlashedPrice));
					?>

		            <?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'InventoryDisplay'),'class'=>'stock'),
			            $model->InventoryDisplay); ?>

	            </div>
```

With

```
	<div id="product_details">
		<div class="row-fluid">
			<div class="span5 product_detail_image">
				<div id="photos">
					<?= $this->renderPartial('/product/_photos', array('model'=>$model), true); ?>
				</div>
				<div class="row-fluid">
					<?php if(_xls_get_conf('SHOW_SHARING'))
						echo $this->renderPartial('/site/_sharing_tools',array('product'=>$model),true); ?>
				</div>
			</div>

			<div class="span7">
				<div class="row productheader">
					<h1 class="title"><?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'title')),$model->Title); ?></h1>
					<?php if(_xls_get_conf('SHOW_FAMILY') && isset($model->family)): ?>
						<h2 class="brand">By: <?= CHtml::link($model->family->family,$model->family->Link) ?></h2>
					<?php endif; ?>
					<?php if (_xls_get_conf('SHOW_TEMPLATE_CODE', true)): ?>
						<h3 class="code"><?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'code')),$model->code); ?></h3>
					<?php endif; ?>

					<div id="<?= CHtml::activeId($model, 'FormattedPrice')?>" class="price">
						<?= $model->getFormattedSlashedPrice() ?>
					</div>

					<?php
						/**
						 * Matrix products have their slashed prices displayed
						 * with the result of an AJAX request.
						 * @see wsmatrixselector.php
						 */
						if ($model->SlashedPrice === null) {
							$display = 'none';
						} else {
							$display = 'initial';
						}
					?>
					<div id="<?= CHtml::activeId($model, 'FormattedRegularPrice') . '_wrap' ?>"
						class="price_reg"
						style="display: <?= $display ?>"
					>
						<?= Yii::t('product', 'Reg')?>
						<span id="<?= CHtml::activeId($model, 'FormattedRegularPrice') ?>" class="price_slash">
							<?= $model->SlashedPrice ?>
						</span>
						<span class="price-savings">
							<?= Yii::t('product', 'You Save'); ?>
							<span id="<?= CHtml::activeId($model, 'FormattedSavingsAmount'); ?>">
								<?= $model->getFormattedSavingsAmount(); ?>
							</span>

							<span id="<?= CHtml::activeId($model, 'FormattedSavingsPercentage'); ?>">
								<?= $model->getFormattedSavingsPercentage(); ?>
							</span>
						</span>
					</div>

					<?= CHtml::tag('div',array('id'=>CHtml::activeId($model,'InventoryDisplay'),'class'=>'stock'),
						$model->InventoryDisplay); ?>

				</div>
```