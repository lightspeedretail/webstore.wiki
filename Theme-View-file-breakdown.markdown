<h1>Introduction</h1>
<p>This article will break down the purpose of each file in the View layer, which can be used as a guide on what files need to be modified for theme development.</p>
<p>There are a total of 55 file which make up the view layer of Web Store 3. This includes layout files which control the major pieces of how a theme looks, individual files for the different sections of Web Store, and some minor files which serve as includes for other files. A few even only contain javascript code and no actual formatting.</p>
<p><strong>It bears repeating that in the course of developing a theme, it is not necessary to replace every time with a theme file since the system is set up to revert to the default file when necessary.</strong> Also, theme files listed should never be directly modified under the views folder, but instead copied and modified in your themes folder.</p>
<h1>Twitter Bootstrap</h1>
<p>Twitter Bootstrap is used in layout, which should make formatting much easier since a lot of this is taken care of for you. Bootstrap divides the screen into 12 columns, and the width of elements is determined by the use of <strong>class</strong> statements in DIV tags that tell how many columns to use. (for example: &lt;div class="span5"&gt;&lt;/div&gt; would use 5 of the 12 columns.)</p>
<p>The Responsive mode is already active in Web Store, meaning that the width of each of the individual columns varies depending on screen size, including collapsing on the iPhone. Layout should be thought of in terms of these columns, never hardcoded widths of any element. Writing width=500px is a very bad thing in Web Store.</p>
<p>It is a requirement of all themes submitted to LightSpeed for our gallery to be responsive and not break this functionality. Your theme must display properly on a desktop, iPad (landscape and portrait) and iPhone. Desktop and iPad should be presentation perfect. With iPhone, each column becomes the width of the screen, leaving the layout in a long single column. While not as perfect as a desktop, the presentation should remain usable.</p>
<h1>Div id's</h1>
<p>All elements in the files have name, or use class elements. Some DIVs have id names, when the element only appears once. Many of the divs use class names since they reoccur within looks (such as the product cell on the grid, for example). If you can make a CSS with new formatting while retaining the same id's and class names, this will make development and ongoing maintenance easier.</p>
<h1>CSS files</h1>
<p>Every theme will call base.css automatically which is provided by the framework to establish system defaults for fonts and some element formatting like buttons. Your theme CSS is free to override anything. The theme itself generally calls at least three CSS files:&nbsp; style.css, which is the bulk of the theme formatting (but not coloring), and then an additional css file that contains color information. The reason for separation is that you can offer multiple color schemes by having different CSS files, and the user can choose them in Web Store's admin panel. Our default Brooklyn theme does this with a <strong>light</strong> and <strong>dark</strong> theme which call light.css or dark.css respectively. You can create as may of these color css files as you wish to create options for the user.</p>
<p>Finally, we try to include a file custom.css which is shipped blank in the theme folder. This way an end-user can further tweak something without modifying a shipping file, which makes upgrading the theme easier as updates are pushed out. File conflicts break automatic updating, so encouraging the user to modify a blank file is better than messing with the style.css.</p>
<h2>/layouts</h2>
<p>The /layouts folder contains the top level files that are used no matter what section or item is being displayed by web store. Files in this folder include the header, footer, column layouts, Meta tags for the HTML header and some special files for credit card processing (which should not be modified).</p>
<table border="0">
<tbody>
<tr>
<td style="width: 200px;"><strong>Filename</strong></td>
<td><strong>Purpose</strong></td>
</tr>
<tr>
<td valign="top">main.php</td>
<td valign="top">Main contains the opening and closing HTML tags as well as calls to the other primary files. No actual formatting is contained in this file.</td>
</tr>
<tr>
<td valign="top">column1.php</td>
<td valign="top">A one-column layout file (meaning the main portion of the site extends from left margin to right margin. Displays widget for breadcrumbs and alert messages. Calls main.php</td>
</tr>
<tr>
<td valign="top">column2.php</td>
<td valign="top">A two-column file, where the primary portion takes up most of the width, with the right-most reserved for a second column of information. (In the case of web Store, the shopping cart) Displays widget for breadcrumbs and alert messages. Calls main.php</td>
</tr>
<tr>
<td valign="top">errorlayout.php</td>
<td valign="top">Dedicated page for error condition (i.e. 404 errors). Does not use column1 or column2, is standalone</td>
</tr>
<tr>
<td valign="top">jumper.php</td>
<td valign="top">Code only, used by payment processors that redirect to another site. Do not modify or override.</td>
</tr>
<tr>
<td valign="top">plain.php</td>
<td valign="top">Blank display page, no HTML headers or anything, used in special cases. Do not modify or override.</td>
</tr>
</tbody>
</table>
<p>As you can see from this, you only have four files to review. You can also create additional layout files (alternatives to column1 and column2).</p>
<h2>/cart</h2>
<p>The /cart folder contains view files that deal with cart display, cart editing and checkout. All files that begin with an underscore _ character are partial files which are included in other files.</p>
<table border="0">
<tbody>
<tr>
<td style="width: 200px;"><strong>Filename</strong></td>
<td><strong>Purpose</strong></td>
</tr>
<tr>
<td valign="top">index.php</td>
<td valign="top">Cart editing (i.e. change qty, remove items from cart)</td>
</tr>
<tr>
<td valign="top">checkout.php</td>
<td valign="top">The checkout file. This is the largest file in all of Web Store. This is primarily a form file, so it outputs the form fields from the CheckoutForm class. The buttons (such as Apply Promo Code, Calculate Shipping and Submit) contain javascript code so any customizations should be careful to not modify this or it may break functionality. The form layout uses standard Yii commands. Some divs are created hidden and are shown based on functionality (such as the credit card form), shown only when a person chooses certain payment modules.</td>
</tr>
<tr>
<td valign="top">jumper.php</td>
<td valign="top">Outputs form only. Do not modify or override.</td>
</tr>
<tr>
<td valign="top">receipt.php</td>
<td valign="top">Final receipt display after checkout has completed. Also can be called from an email message or at a later date.</td>
</tr>
<tr>
<td valign="top">_cartitems.php</td>
<td valign="top">Inner table of actual cart contents.</td>
</tr>
<tr>
<td valign="top">_cartjs.php</td>
<td valign="top">Javascript code only, do not modify or override.</td>
</tr>
<tr>
<td valign="top">_cartaxes.php</td>
<td valign="top">Inner table of taxes on a cart</td>
</tr>
<tr>
<td valign="top">_facebookwall.php</td>
<td valign="top">Post to Facebook, used on final receipt to allow customer to post message to wall for advertising purposes</td>
</tr>
<tr>
<td valign="top">_googleconversion.php</td>
<td valign="top">Code only for Google conversion tracking, do not modify or override</td>
</tr>
<tr>
<td valign="top">_paymentform.php</td>
<td valign="top">Inner form used for certain payment modules when additional fields are required.</td>
</tr>
<tr>
<td valign="top">_sharecart.php</td>
<td valign="top">Popup form for sharing a cart (i.e. emailing to a third party)</td>
</tr>
</tbody>
</table>
<h2>/custompage</h2>
<p>The /custompage folder contains view files that deal with custom pages. Keep in mind that most of the tabs on the home page, such as About, Terms and Conditions, Top Products, New Products, etc are all custom pages generated by the user, and all use a single template file.</p>
<table border="0">
<tbody>
<tr>
<td style="width: 200px;"><strong>Filename</strong></td>
<td><strong>Purpose</strong></td>
</tr>
<tr>
<td valign="top">index.php</td>
<td valign="top">Primary file for any custom page display. Also includes code for slider widget. Inner contents generally are read from MySQL database and will be under user's control through Admin Panel.</td>
</tr>
<tr>
<td valign="top">contact.php</td>
<td valign="top">Contact Us form, email form for soliciting question and submitting to store.</td>
</tr>
</tbody>
</table>
<h2>/mail</h2>
<p>The /mail folder contains view files that are used in emailed receipts. None of these files are displayed normally on the website. Because they are used in email, CSS should be inline instead of externally referenced since many email clients block remote CSS or other files due to security issues.</p>
<table border="0">
<tbody>
<tr>
<td style="width: 200px;"><strong>Filename</strong></td>
<td><strong>Purpose</strong></td>
</tr>
<tr>
<td valign="top">_cart.php</td>
<td valign="top">File for emailing a cart. Will pull _cartitems from /cart folder</td>
</tr>
<tr>
<td valign="top">_contactform.php</td>
<td valign="top">Contact Us form template to send results of /custompage/contact.</td>
</tr>
<tr>
<td valign="top">_customerreceipt.php</td>
<td valign="top">Emailed receipt upon completion of checkout.</td>
</tr>
</tbody>
</table>
<h2>/myaccount</h2>
<p>The /myaccount folder contains view files for viewing and editing customer account details. Also used when a customer is registering for a new account.</p>
<table border="0">
<tbody>
<tr>
<td style="width: 200px;"><strong>Filename</strong></td>
<td><strong>Purpose</strong></td>
</tr>
<tr>
<td valign="top">index.php</td>
<td valign="top">Primary My Account menu, displays address book, order history, Wish Lists and SROs if enabled</td>
</tr>
<tr>
<td valign="top">edit.php</td>
<td valign="top">Form for editing account details</td>
</tr>
<tr>
<td valign="top">address.php</td>
<td valign="top">Form for adding or editing an address book entry</td>
</tr>
</tbody>
</table>
<h2>/product</h2>
<p>The /product folder contains view files for viewing product details.</p>
<table border="0">
<tbody>
<tr>
<td style="width: 200px;"><strong>Filename</strong></td>
<td><strong>Purpose</strong></td>
</tr>
<tr>
<td valign="top">index.php</td>
<td valign="top">Primary product detail page. Like checkout, this is a longer page and contains some javascript especially related to matrix items because portions of the page update via AJAX depending on customer selections. Also AJAX buttons for adding to Wish list and adding to cart.</td>
</tr>
<tr>
<td valign="top">_photos.php</td>
<td valign="top">Inner layout page for product photos (primary and additional). Also contains javascript to handle zoom functionality.</td>
</tr>
<tr>
<td valign="top">_matrixdropdown.php</td>
<td valign="top">Inner layout page for color and size matrix dropdowns, primarily Javascript code.</td>
</tr>
</tbody>
</table>
<h2>/search</h2>
<p>The /search folder contains view files for search results, which ALSO is the primary viewing grid during normal navigation. Nearly all "browsing" is in fact a search (such as clicking a category from the products menu is in fact running a search by category), so these pages are used for almost all product viewing other than the details page.</p>
<table border="0">
<tbody>
<tr>
<td style="width: 200px;"><strong>Filename</strong></td>
<td><strong>Purpose</strong></td>
</tr>
<tr>
<td valign="top">index.php</td>
<td valign="top">Advanced search form, viewed when clicking + by search bar</td>
</tr>
<tr>
<td valign="top">grid.php</td>
<td valign="top">Primary grid layout for products. Repeats inner cell for each product on grid, contains pagination widget on bottom</td>
</tr>
</tbody>
</table>
<h2>/site</h2>
<p>The /site folder contains pages which are used along with layout for all navigation. Most of these pages are included in other views, again designated by the underscore charater.</p>
<table border="0">
<tbody>
<tr>
<td style="width: 200px;"><strong>Filename</strong></td>
<td><strong>Purpose</strong></td>
</tr>
<tr>
<td valign="top">index.php</td>
<td valign="top">This is, ironically, a little used page, only displayed if the user sets Web Store to display it to a new visitor instead of the normal product grid. This file should be included in your theme but not modified since it's only there for specific customer customizations.</td>
</tr>
<tr>
<td valign="top">category.php</td>
<td valign="top">(candidate for deletion, was designed to display categories in a grid format but system should call grid.php instead since it's common)</td>
</tr>
<tr>
<td valign="top">error.php</td>
<td valign="top">Error 404 page, works in conjunction with /layout file of same name</td>
</tr>
<tr>
<td valign="top">map.php</td>
<td valign="top">Sitemap, largely widget code to display directory of all pages.</td>
</tr>
<tr>
<td valign="top">_footer.php</td>
<td valign="top">Include file for page footer, displays store name, address, hours by default</td>
</tr>
<tr>
<td valign="top">_google.php</td>
<td valign="top">Code only for google analytics, do not modify or override</td>
</tr>
<tr>
<td valign="top">_head.php</td>
<td valign="top">HTML head data, i.e. title, meta tags, etc. Rarely needs modifying since should call CSS files from your theme automatically.</td>
</tr>
<tr>
<td valign="top">_header.php</td>
<td valign="top">Header of site, including store banner, login button and language menus (if enabled) that appear on top of each page during navigation.</td>
</tr>
<tr>
<td valign="top">_login.php</td>
<td valign="top">Popup dialog box for logging in user, form for username and password</td>
</tr>
<tr>
<td valign="top">_menu.php</td>
<td valign="top">Calls menu widget for top menu navigation (candidate for deletion, possibly not used)</td>
</tr>
<tr>
<td valign="top">_navigation.php</td>
<td valign="top">Calls menu widget for product menu, tabs for additional menuing across top</td>
</tr>
<tr>
<td valign="top">_sharing_footer.php</td>
<td valign="top">Code only, for social sharing code that needs to be at bottom of page. Do not modify or override</td>
</tr>
<tr>
<td valign="top">_sharing_header.php</td>
<td valign="top">Code only, for social sharing code that needs to be at top of page. Do not modify or override.</td>
</tr>
<tr>
<td valign="top">_sharing_tools.php</td>
<td valign="top">Code only, sharing buttons for social networks.</td>
</tr>
<tr>
<td valign="top">_sidecart.php</td>
<td valign="top">Side shopping cart display, used by column2.php layout file to display shopping cart alongside normal page content.</td>
</tr>
</tbody>
</table>
<h2>/sro</h2>
<p>The /sro folder contains view files for SROs (Service Repair Orders). Not all webstores use this feature but those who do repairs for electronic equipment will allow customers to review repairs and status online.</p>
<table style="width: 501px; height: 82px;" border="0">
<tbody>
<tr>
<td style="width: 200px;"><strong>Filename</strong></td>
<td><strong>Purpose</strong></td>
</tr>
<tr>
<td valign="top">sro.php</td>
<td valign="top">SRO layout file</td>
</tr>
<tr>
<td valign="top">_sroitems.php</td>
<td valign="top">Inner table of products on an SRO</td>
</tr>
<tr>
<td valign="top">_srorepairs.php</td>
<td valign="top">Inner table of labor line items on an SRO</td>
</tr>
</tbody>
</table>
<h2>/wishlist</h2>
<p>The /wishlist folder contains view files that are used in wish lists (or gift registries), where a shopper can mark items they wish to purchase at a later date. Also used by certain stories as bridal registries or other public registry functionality.</p>
<table border="0">
<tbody>
<tr>
<td style="width: 200px;" valign="top"><strong>Filename</strong></td>
<td valign="top"><strong>Purpose</strong></td>
</tr>
<tr>
<td style="width: 200px;" valign="top">index.php</td>
<td valign="top">Primary view file for listing all wish lists on customer account, menu to other options</td>
</tr>
<tr>
<td style="width: 200px;" valign="top">create.php</td>
<td valign="top">Create/Edit a wish list, including title, visibility, etc.</td>
</tr>
<tr>
<td style="width: 200px;" valign="top">search.php</td>
<td valign="top">Search for a wish list, including on another user's account if enabled</td>
</tr>
<tr>
<td style="width: 200px;" valign="top">view.php</td>
<td valign="top">Display the product contents of a wish list. Can be used in edit or read only mode.</td>
</tr>
<tr>
<td style="width: 200px;" valign="top">_addtolist.php</td>
<td valign="top">Popup called by /product/index.php details page when Add To Wish List is cilcked. This is only displayed if the user has more than one wish list, to ask which list to add to.</td>
</tr>
<tr>
<td style="width: 200px;" valign="top">_edititem.php</td>
<td valign="top">Edit product item on wish list, optionally delete</td>
</tr>
<tr>
<td style="width: 200px;" valign="top">_sharelist.php</td>
<td valign="top">Popup form to email a wish list to an email address</td>
</tr>
</tbody>
</table>