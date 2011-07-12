# Basic Customization of WebStore 2.1.x

## Introduction

The purpose of this document is to provide a basic outline of the construction of the WebStore and provide guidance to make simple formatting changes. This will be useful for those wishing to modify items such as colors, basic layouts, text changes and other changes in the appearance of their WebStore. Actual programming changes will be covered in our [[Advanced Customization of WebStore 2.1.x]] document.

Users of this document should have a basic understanding of HTML and CSS, as well as a rudimentary understanding of PHP. (Changes in this document are not specific to PHP, however, a familiarity with PHP will help you avoid changing the wrong items and breaking functionality of the website.

## Template Structure

Visual customizations are all done through the template files that are a part of the WebStore installation. Under the root folder of your WebStore, you will find the <b>/templates</b> folder and insider are the three template sets that ship with WebStore 2: <b>basic, deluxe, and framework</b>. You will also see an <b>admin</b> folder which contains templates for the Web Admin panel. Under normal circumstances, you will not be modifying Admin templates.

The template set that you wish to use is set under the Web Admin panel (Tools->Web Store->Admin Panel->Configuration->Appearance->Store Template). This dropdown reads the folders from the /templates folder and displays them as options to choose from. By creating a new folder under /templates, you create a new dropdown option in the Web Admin panel.

<b>BEST PRACTICE:</b> To make customizations, we high recommend making a copy of one of the template folders and making your customizations there, leaving the originals untouched. This way you can not only switch easily if you need, but you also leave the original as a point-of-reference in case you need to see an unmodified version.


## Basic Web Store 2.1.x Customization Transition

For users who have used Web Store 1.3 templates with minimal customization (i.e. addition of header and subheader graphics in the Web Store setup panel), minimal customization will be required for the transition to Web Store 2.0. Once Web Store 2.0 is installed, and the web host is configured, upload your Product information to the store the same way you have done in 1.3.

1. Select the Products you wish to sell on the Web Store by check- ing the Sell on Web Store option in the Web tab of the Product card. If transitioning from 1.3 to 2.0, these Products should already have this checkbox selected.
2. If you have not already done so, configure your Web Categories and Web Keywords. If they are already configured, no modification is necessary to maintain the same structure in the new Web Store.
3. Finish configuring the Web Store 2.0 Admin panel as outlined in the Web Store 2.0 PDF document on the training page of xsilva.com.
4. Click the Update Store button of the Web Store setup panel under the Tools menu. Alternately, you can configure the upload/ update of the Web Store to happen on a schedule in the Setup tab of the Web Store setup panel.
5. When the Web Store has been updated, confirm that your categories and product information has been maintained. Contact Xsilva Support with any questions.


For a complete explanation of Web Store 2.0 installation, please see the Web Store 2.0 Installation Guide. If you are not hosting with Xsilva, be sure that you do not overwrite your Web Store 1.3 files on your web host.

Web Store 2.0 allows the addition of a header graphic for your corporate branding in the Web Store Admin panel (**Tools > Web Store> Admin Panel > Appearance > Header Image**). While the resolution of the graphic is suggested to be no larger than 760x115 pixels, you can add images of other dimensions by modifying your template CSS file. To add a header image, outline the path on the web host which contains the image you wish to add.

## Advanced Web Store 1.3 Customization Transition

Advanced customization for Web Store 1.3 can be divided into two categories - design and functionality extension.
Regarding functionality extension, many features that may have been added as customization options to Web Store 1.3 may be features that have been included with the feature set of Web Store 2.0. Review the feature set of Web Store 2.0 to verify if the feature(s) you have customized to 1.3 are now standard in 2.0. However, because the architecture of Web Store is completely different between ver- sions, the addition of existing functionality to 1.3 may have to be rewritten for 2.0, and, in some cases, may not be possible to add to 2.0.

Some design elements that have been customized in 1.3 may be able to be transitioned to 2.0, depending on the complexity of your customization.

Although you may need to make further adjustments, the basic ele- ments of the CSS file of your Web Store 1.3 can be transitioned to the CSS file of your Web Store 2.0 using the following steps (If you have renamed defaults.css, please replace “defaults” in these steps with your filename):

1. Log in to your Web Store 1.3 installation via FTP.
2. Backup “templates/<nameoftemplate>/default.css” to your
desktop.
3. Backup “templates/<nameoftemplate>/css/images directory” to your desktop, and backup “templates/<nameoftemplate>/ images directory” to your desktop.
4. Log in to your Web Store 2.0 installation via FTP. 
5. Inside the “templates” directory, duplicate either the “deluxe”
directory or the “basic” directory. 
6. Rename the duplicated directory to a custom name of your
choice in the format of **yourdirectoryname** (no spaces) 
7. Upload “default.css” from your desktop to “yourdirectoryname/
css/”.
8. Upload the contents of the “images” directory from your desk- top to “yourdirectoryname/css/images/”
If prompted, replace any files requested. 
9. Open “yourdirectoryname/index.tpl.php”, and after line 76 add: `<link rel="stylesheet” type="text/css" href="<?= templateNamed('css') ; ?>/default.css" />`
10. Save file.
11. Enter the path of your header image from Web Store 1.3 via the
Web Store 2 Admin Panel.
12. Select your custom template in the Web Store 2 Admin panel at **Configuration > Appearance > Template**.

## Naming Convention

The naming convention of the CSS file is also outlined below, in a short guide to the IDs and Classes that control the layout of Web Store 2.0.
	
	ID Example: #example 
	Class Example: .example 
	* anything that follows the ID or class
		Example: #example .subexample 
		Example: .example_subexample 
		Example: #example p
	
## Key CSS categories

<table>
 <tr><td>header*</td><td>header elements including top banner</td></tr>
 <tr><td>nav*</td><td>header elements including top banner</td></tr>
 <tr><td>breadcrumbs*</td><td>Breadcrumb path for nagivation</td></tr>
 <tr><td>pagination*</td><td>Page numbering on breadcrumb bar</td></tr>
 <tr><td>product*</td><td>product grid</td></tr>
 <tr><td>sidebar*</td><td>Sidebar modules (Order Lookup, Wish List)</td></tr>
 <tr><td>shopping*</td><td>Mini shopping cart, displayed while navigating</td></tr>
 <tr><td>product_details*</td><td>Product details page with full descriptions</td></tr>
 <tr><td>cart*</td><td>Full cart display/editing</td></tr>
 <tr><td>products_slider*</td><td>Slider display used on Top/New, etc pages</td></tr>
 <tr><td>receipt_*</td><td>Used on cart page, price breakdown and Submit Order</td></tr>
 <tr><td>login*</td><td>Login top menu bar, popup login display</td></tr>
 <tr><td>customer*</td><td>customer registration page and forms</td></tr>
 <tr><td>Registry*</td><td>Wish List aka Gift Registry pages</td></tr>
 <tr><td>footer*</td><td>footer elements</td></tr>
 <tr><td>sto*</td><td>Order lookup page</td></tr>
 <tr><td>offline*</td><td>Display page when store is offline</td></tr>
</table>

## Changing Templates

Web Store 2.0 ships with a number of templates. You can change the almost anything in the templates. For maintenance purposes, we recommend that you duplicate one of the existing template folder and give it a new name. E.g. duplicate deluxe folder and rename it as my_deluxe folder. Go to Admin Panel to change the template to your new template folder.

A few notes on changing templates:

All css classes are defined in the templates/[your template]/css/westore.css file. Feel free to modify any css definitions here. - Use firefox’s firebug or Safari’s developer menu to find out what elements are being styled using what css class.
index.tpl.php is the main server of all html content. It has a mainPnl element which pulls contents from other template files.

* All template file names should match their counterpart file names in xlsws_includes folder.
* Templates used in emailing are prefixed email_*
* There are some template files which are included as repeating elements. E.g. product image and data in search list page, cart items etc. These template files are named suffixed as _item.

You will find that often a whole component is rendered using a statement like <?php $this->someItem->Render(); ?>. These components can be modified on the fly during render. Since they are qcontrols, there are several ways you can modify them:

* Find out there class type by doing _xls_log(get_class($this->someItem))
* Go to http://api.qcodo.com to look properties and methods available on the object
* You can modify the member variables on the fly <?php $this->someItem->Render(‘CssClass=MyClass’ , ‘Text=My text’); ?>
* You can also modify before Render. E.g. the above statement can be changed as <?php $this->someItem->CssClass = ‘MyClass’ ; $this->someItem->Text = ‘My Text’; $this->someItem->Render(); ?>
