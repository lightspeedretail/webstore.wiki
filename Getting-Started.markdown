## Help, where do I start customizing?

This guide is designed to get you going quickly on making theme changes. We will give you some quick tips on what's going on with themes and how to quickly make changes.

### I just want to start playing

If you're the kind of person who likes to just dive in, follow these steps:

1. Go into Admin Panel (if you're a designer and need external Admin Panel access, sign up as a customer on the Web Store and then have the Store Owner grant admin access to the account)
1. In Admin Panel, click on Themes, then Manage My Themes
1. For your selected theme, scroll to the bottom and click "Copy selected theme for customization" (for example, "Brooklyn")
1. Admin Panel will alert you that a copy has been made (for example, as "brooklyn-copy")
1. Access the Web Store files via FTP and look in the /themes folder for your /brooklyn-copy folder

This copy will now be active on Web Store and any of the files under /themes/brooklyn-copy will be available for you to modify. 

At the end of your development process, return to Admin Panel->Themes->Manage My Themes and choose the "Remove unchanged files from selected theme" option. This will remove any files that were copied that you did not modify, which allows updates to the core program to "bleed through" to your theme.


### What kinds of things can I change in a Theme?

Depending on how many changes you wish to make, your custom theme can be as simple as CSS modifications, or use heavier changes in some of theme layout files.

The /css folder under your theme will contain all your stylesheets. Several CSS files are loaded, sometimes depending on theme options currently set. (For example, choosing a different color can point to different .css file, such as light.css or dark.css)

Custom.css is always a great place to put minor CSS changes that are simple overrides of other files. Custom.css is always loaded last, so an element name with a change will take priority here (and this file will be carried along for template upgrades). Copy items from style.css and make changes as you desire in custom.css. <strong>Note if your changes are limited to CSS in this file, you don't even have to make a copy of it per the directions above, just edit custom.css in the theme css folder directly. Custom.Css is always shipped blank and is the recommended place for minor tweaks. The system will take care of this file when themes are updated.</strong>

If you are a designer making a theme specifically for one business, you can use custom.css for this (recommended) or modify other files they may be highly specific to your store. If you are a professional designer making a theme to sell, we recommend keeping color options in their own css files separate from the positioning normally contained in style.css. This allows you to offer customers color options through Admin Panel. (See [[Creating Customizable options for a Theme|https://github.com/lightspeedretail/webstore/wiki/Creating-customizable-options-for-a-Theme]])

### Turn on debug mode, especially for playing with CSS

The Yii framework that Web Store is built on ([[yiiframework.com|http://yiiframework.com]]) uses caching especially for CSS files. This means that you may not see changes while editing. You can temporarily uncomment two lines in the root /index.php that have YII_DEBUG in them. This should disable caching.

If you are still not seeing CSS changes, two additional steps are to clear subfolders under /assets (don't delete the /assets folder itself), and remember your own browser also has a cache which may need to be cleared.

### I want to start moving menus around

By this point, if you want to start modifying the layout structure itself, we highly recommend stopping at this point and going through the document [[https://github.com/lightspeedretail/webstore/wiki/Developing-Themes-for-Web-Store-3]] to dive deeper into the structure of how themes are put together.

