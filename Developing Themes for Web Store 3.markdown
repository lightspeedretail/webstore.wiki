#Developing Themes for Web Store 3

##Introduction
This document will detail how Themes are created for the new Web Store. Themes are variations in color, styling and limited object placement that affect the display of Web Store products and information. (Prior versions of Web Store used the term "templates", but we have switched to using "Themes" both because it is the preferred terminology of the Yii framework that Web Store is built upon, and to differentiate from the old system since the files work differently.)

##View layer structure
Web Store is built on the Yii framework (http://www.yiiiframework.com), an MVC framework for PHP. The files that control the layout of the store are in the View Layer, which largely contains HTML and CSS, as well as PHP commands from the framework to display the various elements. The View layer in Yii is hierarchical, made up of broad layout files which control major components of the layout (headers, sidebars, footers, etc), with individual files for the individual pieces.

##Layout files
The top of the pyramid is the "layout" file. There are two layout files in a default Yii installation, "column1.php" and "column2.php". As you can probably tell by their names, these control the layout in either a single column (the entire width of the page), or in two-column format. For Web Store purposes, column1 is used whenever we wish the content to display all the way across, such as on the checkout page. Column2 is used when we display content taking up about 70% of the page, with our shopping cart and sidebars displaying along the right side in a second column.

No matter if you're using column1 or column2, they each call a file main which is the primary HTML wrapper page. (Note that all view and theme files are .php files, but for convention, we won't keep repeating the extension here. You can assume a file such as "main" is named "main.php".) Main is the file that begins "&lt;!DOCTYPE html&gt;" and ends by closing our "&lt;/body&gt;" tag. Main in turn calls other files, for things like our &lt;head&gt; meta data, menus, navigation bars, etc. All of these files are located in /protected/views/layouts which you can view.

Web Store has a default programmed in for each type of page (i.e. checkout uses column1, but custom pages, product display, customer registration, etc. all use column2). However it is possible to override this within the template files, as we will discuss later.
Important: There is a Yii documentation page which discusses the hierarchy and view flow which you should read at http://www.yiiframework.com/wiki/249/understanding-the-view-rendering-flow/

##Files for each controller

In MVC parlance, a Controller can be thought of as a major section of Web Store. For example, we have a Product controller which is responsible for all the product detail pages. We have a Custom Page controller which is responsible for all custom pages. The Cart controller is responsible for both cart display and editing, and the entire checkout process. There's even a Site controller which handles functions that are global no matter where you are in Web Store, such as the menuing, login button, headers and footers.

For every major Controller, there is a set of corresponding View files that go with it. In the /views folder, you'll see subfolders that match each of these Controller names. The cart subfolder contains our view files that belong to anything cart related, such as displaying the cart and our checkout. The mail subfolder are for view files that deal with anything sent by email, such as receipts to the user, or when someone uses the Contact Us form to email the store.

The structure of these folders makes it very easy to find and customize the portion of the program you're looking for. If you wish to change how the headers or footers look, these can be found in the site view folder since the Site controller handles the global functions.

Within each folder, you will see regular files and some that begin with an underscore character, such as _login.php. Any file that begins with an _ character is a small, very specific piece of a page that's included in some other view file (through what's called a renderPartial() command). The _login only contains the login button that's used on every page. Some view files contain only javascript code, such as _google so there's nothing within them that really needs to be formatted.

<img src="/attachments/token/cky11umkzcg84pg/?name=Screen+Shot+2013-03-31+at+4.50.09+PM.PNG" alt="Screen_Shot_2013-03-31_at_4.50.09_PM.PNG" />

##The difference between Themes and View Layer files
It is important to note that when you customize Web Store, you should not touch any of the View Layer files directly. In fact, on hosted systems, these files are marked as read-only to prevent changes from the outside. Instead, we have Themes, which override the view layers in places where we wish to customize the layout.

In Web Store (and in Yii in general), Themes act as "onion layers". If the system finds a theme file for a specific function, it will use it to override the default functionality of the system. If it does not find a page, the system will simply use the default view.
This means that it is not necessary to copy every view file to begin making customizations. Unlike the old system where you always began with a complete copy of a template set -- all 35 files -- to make it your own, Web Store 3 only requires you to copy or create files for specifically what you wish to change.

As an example, let's look at the file /protected/views/product/index.php file which is the file that handles our product detail page. If this is the only page that you'd like to modify how it looks, but are generally happy with the rest of the template, then the procedure would be as follows:

<ol>
<li>Under /themes, create a new theme name for your custom project. Because we're making changes to the default Brooklyn, we'll just use brooklyn-modified to be simple.</li>
<li>Under our new folder, we create a views folder which will act as an override to the default views folder in Web Store</li>
<li>Inside views, we will create a folder product which again, acts as an override to the regular views/product folder. (You can see what we're doing here, we're duplicating the folder structure of what we're replacing.)</li>
<li>Finally, we can make a copy of the index.php from the original and place it in our custom /themes/brooklyn-modified/views/product folder</li>
<li>Make any changes to our copy we wish.</li>
<li>In Admin Panel, change to the Brooklyn Modified theme (which is automatically discovered by Web Store).</li>
</ol>

Once this is done, you can navigate the site and view a product. The site display will continue to use the default files, but the product details page will use your modified file. Because it finds this file, it overrides the behavior here -- but all other files, because they're missing in your theme folder, revert back to the default.
This means in practice, that creating a new theme can be as simple as creating a new CSS file with changes in colours and fonts, in a themes folder (such as /themes/brooklyn-modified/css/style.css), because the system will use your custom CSS with the default layout files. To make more customizations, just keep copying the specific files you're interested in.

You should never end up creating a theme that replaces 100% of the files because many of the files, such as javascript code or very specific pieces, should be unnecessary or pointless to change. Also, any bug fixes that are made to the view files at any point would only be effective if you have NOT copied that particular file within your theme. For that reason, only override what's absolutely necessary and let the system continue to use the defaults in all other cases.

It is also possible to override the layout files in the same way. Just as you duplicate the folder structure for the view files themselves, you can create /themes/brooklyn-modified/views/layouts and place a file such as main.php to override that particular file. As with the other view files, you should only override what is absolutely necessary to do your customizations.

##Viewsets

In order to make current and future customization easier and more orderly, Web Store uses the concept of viewsets. Simply put, a Viewset refers to the complete collection (set) of master view layer files upon which themes are based. At release time, the only viewset available is called cities. The default theme for Web Store 3 is Brooklyn (a port of the template set from Web Store 2.5.) For purposes of organization, derivative themes based on a viewset would follow a matching naming convention. In the case of cities, other themes would also carry city names so as to be easily identifiable (by technical support, for example) to which viewset they belonged. Thus in addition to Brooklyn, themes could be called "Miami", "Tokyo", etc, or any city-sounding names such as anything ending in "ville". Future viewsets developed by LightSpeed will carry a different moniker (to choose an example,&nbsp; "mountains") and those derived themes would be named to match.

The viewset itself is located under the protected folder, and is named views-cities. All viewset folders will always be named using "views-" followed by the name. Names should be all lower case with no spaces. Admin Panel looks for this pattern when displaying available viewsets to the user, and Admin Panel will point to the correct folder automatically for whatever viewset the user has chosen (this is done by a symbolic link on the web server itself).

Third-party companies may choose to create their own viewsets and their own theme collections, to be entirely supported by that company. Default functionality (for example, buttons that submit AJAX requests like the Apply Promo Code button on checkout) should still function as expected by formatting and submitting requests in the same way. Practically speaking, we recommend that companies begin with simpler theme development based on cities and only develop viewsets if they wish to radically alter the layout of the views or they have specialized needs.

It should be noted that it is technically possible to completely supersede the viewset by creating a theme which contains every file normally found in the viewset, meaning that Web Store would use all the theme files and none of the underlying view files. In this instance, you are no longer really using the view from Web Store. However, this violates the principle of how views and themes work together and is not recommended. If you are changing enough files where little of the view is being used, this may be a case where creating your own viewset is a consideration.


##Twitter Bootstrap
The views have been designed using Twitter Bootstrap layout, a set of files which makes design easier. Twitter Bootstrap (http://twitter.github.com/bootstrap/) has been included as part of a Yii extension, so the file are always loaded. This is why you do not find the links to the files in the HTML Header document. Yii adds them as part of the display process.
The most used portion of Twitter Bootstrap in Web Store is the grid system for layout. The grid system divides up the page into 12 columns, and your view files use &lt;div class&gt; statements to specify with (such as &lt;div class="span5"&gt;My Content Here&lt;/div&gt; to display content using 5 columns). It is high recommended you read up on columns at http://twitter.github.com/bootstrap/scaffolding.html#gridSystem since they will assist greatly in layout.

One advantage of using the grid system is proper collapsing on smaller screen sizes. For example, a page with hardcoded widths may display incorrectly on an iPad or iPhone, or force the user to zoom in and out and scroll to view the content. Proper use of a grid means that the screen will resize automatically and look correct on each platform. The Brooklyn theme on a desktop will also show on an iPad, and you will even see scaling differences between iPad landscape and portrait mode as you turn the device. It will always present correctly.)
Any modifications to themes should not break this functionality, and your templates should operate correctly on both platforms. (Submissions to the template gallery will be tested for this functionality.) iPhone is particular challenge and we are generally more forgiving of "perfection" when displaying on an iPhone. However, the template should still be usable to navigate products and perform a checkout.

Because Twitter Bootstrap is always installed, you can use anything available in the package. There is also default css loaded by Web Store that we have used for buttons in lieu of Twitter Bootstrap buttons. You are free to use either.

The Brooklyn 2.5 template used a collapsable css called skeleton.css from http://www.getskeleton.com for its layout. Although the new theme was converted to Bootstrap, Web Store still ships with the skeleton.css file if you wish to use it as an alternative.

##The config.xml
Each theme folder should contain a file called config.xml which is read by Web Store Admin Panel to display titles and options for the theme. As an example, here is the contents of the Brooklyn theme config.xml:

	<config>
	    <viewset>cities</viewset>
	    <name>Brooklyn</name>
	    <thumbnail>http://staging.4004.lightspeedwebstore.com/themes/brooklyn-thumbnail.png</thumbnail>
	    <version>2.0.0</version>
	    <description>Our default template, suitable for any type of business.</description>
	    <credit>Designed by LightSpeed</credit>
	    <subthemes>
	        <subtheme>
	            <name>Light</name>
	            <css>light</css>
	        </subtheme>
	        <subtheme>
	            <name>Dark</name>
	            <css>dark</css>
	        </subtheme>
	    <subthemes>
	</config>

As you can see, the config.xml defines what viewset this theme belongs to, it's display name, it's version number (so automated updates can work properly), a description to display in the gallery, design credit, and the options for colors. Each color is loaded as a supplementary css file in addition to the style.css file for the template.

##Getting Started

FIRST:&nbsp; Note that if you are going to be doing theme development, turn on DEBUG mode while you're working because otherwise CSS changes will not be immediate shown because of caching. Edit the root file index.php and uncomment out the two lines with YII_DEBUG in them. You can leave this on until you have finished development.

The default theme, Brooklyn, represents a basic example of a theme. Within the /themes/brookyn folder, the only subfolder is the css folder which contains our style.css as well as images that are used as part of that CSS. There are no view files since as the default, it simply reverts back to the viewset for all the layout structure.

To begin creating your own theme, you can make a copy of the brooklyn theme folder and modify the CSS file. Every element in all of the view files has been identified with either a class id tag or a class name, which correspond to the CSS file. Note that the Brooklyn CSS file contains very few width statements (and even then mostly on tiny items) because with the grid system, hard-coding widths of elements is undesirable.

It also contains instructions at the bottom for sizing down certain elements such as fonts for smaller screens, which helps aide the display on the iPad.

If you find that CSS changes are not sufficient for implementing your design, begin by copying the select view files you need as described above, under your theme/views folder. Note that changing PHP code should be avoided, but the files have been formatted to be very linear and easy to navigate.
