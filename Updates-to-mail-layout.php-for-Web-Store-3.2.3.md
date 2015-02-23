As part of Web Store 3.2.3 we made some changes to the email template codes. Those changes target aspect ratio of header image/logo. Any theme that was copied between the release of 3.2.2 and 3.2.3 will need to be updated manually.




The following changes are required to update mail-layout.php:

The mail-layout file is located in your copied theme directory. Typically any theme that was copied can be found under the following path /themes/{name of the copied theme}copy so for a copy of brooklyn2014 you would go under /themes/brooklyn2014

Navigate to /views/layouts/mail-layout.php
`								<td align="left" height="54" bgcolor="#eeeeee" style="padding-top: 20px;padding-bottom: 20px;">
									<?=
										CHtml::link(
											CHtml::image(
												$this->pageAbsoluteHeaderImage,
												Yii::t('email','{storename}',
													array('{storename}' => _xls_get_conf('STORE_NAME')
													)
												),
												array(
													'width' => '300',
													'height' => '54',
													'style' => 'display:block;'
												)
											), $this->createUrl("site/index"));
									?>
								</td>`



