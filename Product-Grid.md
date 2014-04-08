[[Prev|https://github.com/lightspeedretail/webstore/wiki/Navigation]] | [[Next|https://github.com/lightspeedretail/webstore/wiki/Product-Detail-Page]]

###/search/grid.php

![](http://s17.postimg.org/87fcesogv/productgrid.png)

###Major Elements

<table>
<thead><tr><th>Element</th><th>Description</th></tr></thead>
<tbody>
<tr><td>Image</td><td>By default, the dimensions of the Listing Image are used (see [[Admin Form article|https://github.com/lightspeedretail/webstore/wiki/Creating-a-Theme-Admin-Panel]])</td></tr>
<tr><td>Description</td><td>The title or name of the Product</td></tr>
<tr><td>Slashed Price**</td><td>If the Web Price is populated the regular price is displayed with a line through it</td></tr>
<tr><td>Price**</td><td>If the Web Price is populated, it is displayed otherwise the regular price is displayed</td></tr>
</table>

** Only Pro has the ability to define a Web price, so Web prices are not relevant in Cloud Web Stores

###Things to Consider

- Remember, through the Admin Panel, [[the user is able to define how many products per page and per line should be displayed|https://github.com/lightspeedretail/webstore/wiki/Design-considerations-and-assumptions#wiki-product-grid-quantities]]. The defaults are set to 3 per line and 12 per page.
> NOTE: The MONACO theme does not currently use the Products per line setting.

- In the case of matrix products, the Price can also be displayed as a range (ex. $10.00 - $20.00).

- CSS governs the 'slash' for the slashed price i.e. it is a CSS style that is applied to the text...
  ```css
  text-decoration: strikethrough;
  ```
  This can easily be overridden via your theme CSS should you wish to display this price in a different way.

### [[Previous|https://github.com/lightspeedretail/webstore/wiki/Navigation]] | [[Next|https://github.com/lightspeedretail/webstore/wiki/Product-Detail-Page]]