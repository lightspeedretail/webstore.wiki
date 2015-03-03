Some Web stores that use the Brooklyn 2014 theme might have a missing breadcrumb and a missing lock icons:

![](https://cloud.githubusercontent.com/assets/5251724/6422787/887a6192-beaa-11e4-8a3b-6b4b0b6df18c.jpg)

![](https://cloud.githubusercontent.com/assets/5251724/6422786/8878e7f4-beaa-11e4-9955-65b7946486aa.jpg)

If your breadcrumb icon is missing on you product page, or your lock icon isn't appearing on your cart and checkout pages you will need to manually update the images paths.

1. Update breadcrumb image path.     
**For all customers** - If you made a copy of the brooklyn2014 theme for customization. Follow the following step to update your column1.php and column2.php.
In themes/brooklyn2014copy/views/layouts/ replace:
    ```
        'homeLink'=>CHtml::link(CHtml::image('/images/breadcrumbs_home.png'), array('/site/index')),
    ```        
   with:
    ```
         'homeLink'=>CHtml::link(CHtml::image(Yii::app()->theme->baseUrl . '/css/images/breadcrumbs_home.png'), array('/site/index')),
    ```
**Self-hosted customers only** - Follow the following previous step to update views-cities3/layouts/column1.php and views-cities3/layouts/column2.php, 


2. Update lock image path.
**Non self-hosted** will get their lock image path updated automatically.
**Self-hosted customers only** - In views-cities3/checkout/index.php and views-cities3/layouts/checkout-confirmation.php and views-cities3/layouts/checkout.php replace:
    ```
        CHtml::image('/images/lock.png', 'lock image ', array('height'=> 14)
     ```       
   with:
    ```
        CHtml::image(
                      Yii::app()->params['umber_assets'] . '/images/lock.png',
                      'lock image ',
                       array('height'=> 14)
    ```
_Note that the lock icon is only meant to appear on stores that have an ssl certificate._