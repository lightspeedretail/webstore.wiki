## Introduction

For a beginning theme designer, it may be unclear what constitutes the "pages" of Web Store. A person looking at the home page for the first time may see lots of menu tabs, product dropdowns, product pages and so forth. How do these sections actually translate into the view files themselves, and how do you locate what you want to change?

We will answer this by providing some relationships between the Web Store sections and the documents

## Where are theme files located

The convention we will use for pathing files will be paths like /views/site/_header.php. This path can be found by going to /themes followed by the theme you are working on. If you are working on "brooklyn-copy", generally a good starting point, the full path would be /themes/brooklyn-copy/views/site/_header.php

## What are the major areas to focus on as a theme designer

Broadly speaking, theme files can be grouped into five areas of concentration:

* Wraparound menus/headers/footers
* Grid display
* Custom Pages
* Checkout
* An optional custom index page

## Wraparounds vs viewport

As you navigate through Web Store, you will notice that many of the elements are consistent from page to page. There's always the login buttons, top menu, and bottom menus and footers. 

When clicking a menu option, or a product itself, the inner portion, or <strong>viewport</strong> will show the content specific to the page. For a product grid, the grid itself will display in this area. For a custom page, this will be populated by the customer's HTML content.

Finally, notice that on most pages, such as in the default Brooklyn theme, the shopping cart and two additional bars appear on the left side. However, if you have an item in your cart and click Checkout, the Checkout page displays the whole width and there is no shopping cart here. For this functionality, there is a change in the column layout file. Most pages use a two column layout (views/site/column2.php) where the second column is where the shopping cart is placed. Checkout uses a one column layout (views/site/column1.php), hence taking up the entire width. (You can specify the layout file used on top of other theme files to override the default.)

## Wraparound files

Generally, all the files for wraparound elements are found in /views/site since these are global files. 

## Where are all the files for tabs?

Other than the products dropdown itself to show categories, each tab corresponds to a separate custom page. These tabs appear on both the top and bottom of the Web Store layout, including things like New Products and the Terms and Conditions.

However, collectively all custom pages use a single layout file (/views/custom/index.php) since the actual content of these pages is under custom control through Admin Panel. Therefore as a designer, you have to consider that the customer will enter their own HTML to appear in the viewport and your design will be limited.