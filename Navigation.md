[[Prev|https://github.com/lightspeedretail/webstore/wiki/Creating-a-Theme-Admin-Panel]] | [[Next|https://github.com/lightspeedretail/webstore/wiki/Product-Grid]]

### /site/_navigation.php

![](http://s25.postimg.org/xbf1x7atb/navigation.png)

## Things to Consider
- Navigation encompasses the category menu and links to custom pages (brooklyn theme)
- In the admin panel you can specify where the custom page links are displayed  
  - Top 
  - Bottom (where links to the site map and privacy policy traditionally are)
  - Blended into the Category Menu

The two most important pieces of code on this page are the following:
```php
$this->MenuTree
CustomPage::model()->toptabs()->findall()
```

The first is the category menu object. This is what you would use to create your menu however you like. The brooklyn theme uses an extension which is based on Yii's CMenu widget. 

The second is the one that finds all the tabs selected to be displayed at the top. The widget offers the ability to include CSS class and id declarations that allow for easy styling through stylesheets.

### [[Prev|https://github.com/lightspeedretail/webstore/wiki/Creating-a-Theme-Admin-Panel]] | [[Next|https://github.com/lightspeedretail/webstore/wiki/Product-Grid]]