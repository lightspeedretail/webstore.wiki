[[Prev|https://github.com/lightspeedretail/webstore/wiki/Reading-the-database]] | [[Next|https://github.com/lightspeedretail/webstore/wiki/Customizing-%28extending%29-a-Web-Store-model-file]]

These directions will cover both creating a new controller, or overriding an existing controller.
To create a standalone custom controller for Web Store 3, use the following directions.

First, create your custom controller file in /custom/controllers using the naming convention XXXXXXController.php for both the filename and the classname inside. Here is the file for SampleController.php
```php
<?php

class SampleController extends Controller
{
    public function actionIndex()
    {
        echo "this is the default index function";
    }
	
    public function actionTest()
    {
        echo "This is the test function";
    }
	
}
``` 

This file is saved as <strong>/custom/controllers/SampleController.php</strong>

Next, we need to tell Yii that this controller exists, and we do this by modifying our /config/main.php file and adjusting (or enabling) the ControllerMap.

In /config/main.php locate the first line listed below (around line 72), uncomment the 'group' of lines, and then update them to read the following,
```php
'controllerMap'=>array(
    'sample'=>array(
        'class'=>'custom.controllers.SampleController',
    ),
),
```
This lets the Yii framework find the controller sample and the correct file it references.

To test our function, we can use URLs such as

http://www.example.com/sample      (this runs the actionIndex function)

http://www.example.com/sample/test (this runs the actionTest function)

 
## Extending/Overriding an existing controller

The instructions are largely the same except that you must extend an existing controller and include the original in your controller file


First, create your custom controller file in /custom/controllers using the naming convention XXXXXXController.php for both the filename and the classname inside. Here is the file for MySearchController.php which we will extend the default SearchController

```php
<?php

Yii::import("application.controllers.SearchController");

class MySearchController extends SearchController
{
    public function actionCustom()
    {
        echo "this is a custom controller";

    }
}
```	     
Note that we must import the original (case sensitive) and then extend it through a new name, in this case MySearchController

Next, we map the controller in /config/main.php

In /config/main.php locate lines 79-83 and uncomment the lines, and update them to read
```php
'controllerMap'=>array(
    'search'=>array(
        'class'=>'custom.controllers.MySearchController',
    ),
),
```
This lets the Yii framework find the custom controller and overrides the /search URL to point to it.

To test our function, we can use URLs such as

 
http://www.example.com/search/custom   (this runs the actionCustom function)

http://www.example.com/search   (this runs the actionIndex function in the ORIGINAL file)


In this way, any previous functions are untouched.

If you wish to override one of the actions, such as actionBrowse(), you would simply define that function in your controller and it would take precedence over the original. (If you need to reference the original, you can use parent:: within your function, useful for adding functionality without really overriding what Web Store already does. For Example:
```php
public function actionBrowse()
{
    //custom functionality here

}
```
would completely override the Browse function /search/browse

However:
```php
public function actionBrowse()
{
    Yii::log("Running a custom browse", 'error', 'application.'.__CLASS__.".".__FUNCTION__);
    parent::actionBrowse();

}
```
would run the actual Web Store function after performing a custom action. (This is important so that future updates on a particular controller aren't lost if you're only interested in supplementing the function.)

###[[Prev|https://github.com/lightspeedretail/webstore/wiki/Reading-the-database]] | [[Next|https://github.com/lightspeedretail/webstore/wiki/Customizing-%28extending%29-a-Web-Store-model-file]]