##Introduction

When designing a new theme, it is important to keep in mind what elements are available to you as a designer from the Web Store system. Also, many settings are provided to the end user which may affect your theme display. To prevent making erroneous assumptions, this document will outline features which may be changed so you can plan accordingly.

### The customer controls certain display options

If you have not already, you should view the options under Admin Panel under Configuration->Display. These options are available to all customers and will affect your theme. Among the options are:

#### The Home Page

You cannot assume that your beautiful landing page (such as site/index.php) will be used by 100% of the customers. The customer can change the site to use the product grid, or any of their custom pages as the default home page. Of course a great presentation page is possible, just as long as you aren't incorporating a feature that assumes all customers will see it.

#### Product Grid quantities

The customer can change how many products are displayed on the grid. These settings are used to create <div> tags for reach row and also in the view file itself such as in /search/grid.php (used for any output that uses the grid, not just search -- it's a bit of a Web Store quirk). 

In this file, note we have code such as...

	echo CHtml::tag('div',array(
		        'class'=>'product_cell span'.(12/$this->gridProductsPerRow)),

…which uses the "12 wide" columns of the Twitter Bootsrap and calculates how many columns are to be used for each product cell. (This is also why the dropdown in Admin Panel offers the user the choice of 1,2,3,4 or 6 wide while skipping 5 since 5 doesn't divide into 12 evenly).        

The user can also set number of products per page which affects the <div> tags that are created (to make sure rows are closed properly). In the future this may also be under the shopper's control to dynamically adjust this but we don't have a way to pass this value quite yet. 

#### Slashed Prices

Customers can enable displaying the original and sale price with the original price slashed (via &lt;strike&gt;). 	        
		       
* The st 
Products per row and per page for the grid
* 