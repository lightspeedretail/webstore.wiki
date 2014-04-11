[[Prev|https://github.com/lightspeedretail/webstore/wiki/Creating-a-custom-controller]] | 

To extend a model file, you can use the /custom/models folder and reference the original file. The example below will change a function in the original Products.php model file.
```php
<?php

namespace Custom;
use Yii;
	
require_once(dirname(__FILE__).DIRECTORY_SEPARATOR.'../../core/protected/models/Product.php');
	
class MyProduct extends Product
{

    /**
     * If we are in multilanguage mode, parse the description and display 
     * only the local language.
     * Otherwise, just display the raw field from the database
     * @return string
     */

    public function getTitle()
    {
        if(_xls_get_conf('LANG_MENU',0))
            return _xls_parse_language($this->title);
        else
            return $this->title;
    }

}
```

In the above example, we have overridden the <code>getTitle()</code> function (called from a view file for products when displaying <code>$model->Title</code>), and added additional functionality.

All changes to model files should be done in this way to avoid modifying anything under /core.

### [[Prev|https://github.com/lightspeedretail/webstore/wiki/Creating-a-custom-controller]] |