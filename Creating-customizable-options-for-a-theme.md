<h1>NOTE config.xml is being replaced with a new style CForm definition in Web Store 3.1 in November 2013.</h1>


It is possible to set certain options for a Theme, including different color options and photo sizes. These options are in a file called **config.xml** which exists in the folder with your other theme files.

Config.xml contains identifiers such as the name, version number and description of a theme, but also establish default value for various configuration keys.

## Sample config.xml

	<config>
	    <viewset>cities</viewset>
	    <name>Los Angeles</name>
	    <thumbnail>losangeles.png</thumbnail>
	    <version>1.0.0</version>
	    <description>A theme designed to generate lots of traffic (haha)</description>
	    <credit>Designed by LightSpeed</credit>
	    <subthemes>
	        <subtheme>
	            <name>Money</name>
	            <css>green</css>
	        </subtheme>
	        <subtheme>
	            <name>Marine</name>
	            <css>marine</css>
	        </subtheme>
	    </subthemes>
	    <defaults>
	        <configuration>
	            <key_name>CATEGORY_IMAGE_HEIGHT</key_name>
	            <key_value>180</key_value>
	        </configuration>
	        <configuration>
	            <key_name>CATEGORY_IMAGE_WIDTH</key_name>
	            <key_value>180</key_value>
	        </configuration>
	        <configuration>
	            <key_name>DETAIL_IMAGE_HEIGHT</key_name>
	            <key_value>256</key_value>
	        </configuration>
	        <configuration>
	            <key_name>DETAIL_IMAGE_WIDTH</key_name>
	            <key_value>256</key_value>
	        </configuration>
	        <configuration>
	            <key_name>LISTING_IMAGE_HEIGHT</key_name>
	            <key_value>190</key_value>
	        </configuration>
	        <configuration>
	            <key_name>LISTING_IMAGE_WIDTH</key_name>
	            <key_value>240</key_value>
	        </configuration>
	        <configuration>
	            <key_name>MINI_IMAGE_HEIGHT</key_name>
	            <key_value>30</key_value>
	        </configuration>
	        <configuration>
	            <key_name>MINI_IMAGE_WIDTH</key_name>
	            <key_value>30</key_value>
	        </configuration>
	        <configuration>
	            <key_name>PREVIEW_IMAGE_HEIGHT</key_name>
	            <key_value>30</key_value>
	        </configuration>
	        <configuration>
	            <key_name>PREVIEW_IMAGE_WIDTH</key_name>
	            <key_value>30</key_value>
	        </configuration>
	        <configuration>
	            <key_name>SLIDER_IMAGE_HEIGHT</key_name>
	            <key_value>90</key_value>
	        </configuration>
	        <configuration>
	            <key_name>SLIDER_IMAGE_WIDTH</key_name>
	            <key_value>90</key_value>
	        </configuration>
	         <configuration>
	            <key_name>PRODUCTS_PER_ROW</key_name>
	            <key_value>3</key_value>
	        </configuration>
	        <configuration>
	            <key_name>PRODUCTS_PER_PAGE</key_name>
	            <key_value>12</key_value>
	        </configuration>
	    </defaults>
	</config>
	
	
### Breakdown

	<viewset>cities</viewset>
	<name>Los Angeles</name>
	<thumbnail>losangeles.png</thumbnail>
	<version>1.0.0</version>
	<description>A theme designed to generate lots of traffic (haha)</description>
	<credit>Designed by LightSpeed</credit>
	
The top elements are descriptive of the template. Please note that <strong>viewset</strong> refers to the collection of view files, and at this time <strong>cities</strong> is the only one available and must be chosen. Other elements are used to display in the Theme gallery.

Version is important as the system will track updates and any changes after release can be versioned and will update through Web Store. 

Thumbnail refers to a .png sample that will exist in your theme folder. Dimensions should be exactly 200x160 px.

For custom designers who are doing a single one-off theme for a customer, you can also add the entry

	<noupdate>true</noupdate>

This will prevent the auto-update mechanism from looking for updates in our Gallery since you will have uploaded the theme separately.


	<subthemes>
	        <subtheme>
	            <name>Money</name>
	            <css>green</css>
	        </subtheme>
	        <subtheme>
	            <name>Marine</name>
	            <css>marine</css>
	        </subtheme>
	    </subthemes>

The user can be presented with a choice of subthemes through the Admin Panel. Subtheme options appear as a dropdown using the <strong>name</strong> name label. The <strong>css</strong> element is the name of a css file.

For this example, a user choosing the Money name would cause the theme to load green.css and a user choosing Marine would load marine.css at runtime. You can see the css name may or may not match the text name, at your choice.

Unless modified, the /site/_head.php file will load CSS files in this sequence:

	<?php Yii::app()->getClientScript()->registerCssFile(Yii::app()->baseUrl.'/css/base.css'); ?>
	<?php Yii::app()->getClientScript()->registerCssFile(Yii::app()->theme->baseUrl.'/css/style.css'); ?>
	<?php Yii::app()->getClientScript()->registerCssFile(Yii::app()->theme->baseUrl.'/css/'._xls_get_conf('CHILD_THEME').'.css'); ?>
	<?php Yii::app()->getClientScript()->registerCssFile(Yii::app()->theme->baseUrl.'/css/custom.css'); ?>
	
Base.css is provided by the framework and style.css is the primary css file which contains dimensions but not coloring. (For custom templates, style.css is generally the file that is modified.)

This is followed by the chosen child theme, pulled from configuration. Finally, custom.css which is shipped blank and is where the customer may make custom changes.

When a theme is updated through Admin Panel, a new version is downloaded and replaces the old version, but <strong>custom.css</strong> is retained so customizations are not lost.

	<defaults>
		<configuration>
			<key_name>CATEGORY_IMAGE_HEIGHT</key_name>
				<key_value>180</key_value>
		</configuration>
		<configuration>
			<key_name>CATEGORY_IMAGE_WIDTH</key_name>
			<key_value>180</key_value>
		</configuration>
		etc...
		
Default values can be provided for configuration keys. The <strong>key_name</strong> key is set to your default value although can be overridden by the user. However in practice, a user will rarely change these values.

These key values are retained if a user switches from one theme to another (but these default values will only be used only to establish the configuration the first time). As a user switches back and forth, the system will remember the user's configuration settings.

Most of the keys are for default image dimensions. You can also optionally add <strong> PRODUCTS_PER_ROW</strong> and <strong>PRODUCTS_PER_PAGE</strong> to set defaults for the product grid (though you should always be mindful the customer can set these to different values and your theme design should never absolutely require certain settings).

* Using Google Fonts within a theme

