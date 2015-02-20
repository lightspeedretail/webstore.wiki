[[Prev|https://github.com/lightspeedretail/webstore/wiki/Other-General-Recommendations]] | [[Next|https://github.com/lightspeedretail/webstore/wiki/Creating-a-custom-controller]]

To research the proper way to read/write to the database through Yii, you can start with [[Creating Records|http://www.yiiframework.com/doc/guide/1.1/en/database.ar#creating-record]] in their docs. There are actually three different ways and they each serve different purposes. 

The primary way to access the database is through the Yii ORM (Object-Relational Mapping), which treats records as objects. You can query for a record using the <code>::model()</code> function to do this for any table. Yii provides functions for automatic parameter passing (binding), such as
```php
Cart::model()->updateAll(
    array(
        'sort_order'=>null),
        'category = :cat',
        array(':cat'=>'shipping')
    );
```
because Yii filters out for injection attacks, etc, instead of writing SQL directly.
	
The Cart is a special case, however. It is actually a Component, that is a middleware layer between you and the tables. If you want to add to, remove or manipulate the shopping cart, you must access it by assigning it to a variable like this:
```php
$objCart = Yii::app()->shoppingcart;
```
And that's it. Now you have the cart and you can use functions found in protected/components/ShoppingCart.php such as <code>addProduct()</code>, <code>clearCart()</code>, <code>updateItemQuantity()</code>, etc. This is what you should do instead of accessing the <code>Cart:: model()</code> directly, since that may change. the ShoppingCart component is the standard object that will remain available for you.

###[[Prev|https://github.com/lightspeedretail/webstore/wiki/Other-General-Recommendations]] | [[Next|https://github.com/lightspeedretail/webstore/wiki/Creating-a-custom-controller]]