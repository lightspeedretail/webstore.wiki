By default, when a shopper visits your online store, Web Store will show the product grid with the first page of products. These are normally the first few products alphabetically (or in whatever order you've chosen under Tools->eCommerce->Admin Panel->Configuration->Appearance->Products->Product Sorting). 

Web Store will allow you to override this and show a replacement page. The header and footer will remain (for example, the header image, tabs and bottom copyright bar), but the internal "viewport" will be overridden with your custom information.

To create a custom welcome or Intro page, here are the steps:

1. Go to Tools->eCommerce->Admin Panel->Pages
2. Create a new page (bottom link)
3. For the Page Key, enter the word: index
4. Enter a title such as your store name.
5. Enter some in text in the large text entry blank. The large text box must have something in it (even if it's just a space) so you can Save these new settings.
6. Below the large text entry blank, you have the Slide Show tags. You can optionally make a new keyword (such as "home") and put this in your products, as well as the Slideshow entry blank here, and the WebStore will then show any product marked with that keyword. See [[How to use Product Sliders|http://www.lightspeedretail.com/modx/en/training/userguide/ecommerce/admin_panel_pages.html#featuredproductsliders]] for additional information on this feature.

As an alternative to the slideshow, you could create a large display graphic (see http://store.invertactionsports.com/index.php for an example of this). That would require uploading the display graphic to the site (normally in the "photos" folder where your banner graphic is) and then using an IMG SRC tag in the Text Entry box. (you can use Raw HTML if you click the small triangle, then the Source button on the upper left of the Text Entry box).

If you used Raw HTML mode, you could then type in an IMG command such as:  `<img src="/photos/homepagegraphic.jpg">`

The fact you've used the keyword "index" means that the Web Store will use this page as the first default page instead of the normal product grid.
