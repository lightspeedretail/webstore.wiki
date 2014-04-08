[[Previous|https://github.com/lightspeedretail/webstore/wiki/Custom-Pages]] | [[Next|https://github.com/lightspeedretail/webstore/wiki/Concerning-viewsets]]

It is important to note that when you customize Web Store, you should not touch any of the View Layer files directly (located under /core/protected/views). In fact, on hosted systems, these files are marked as read-only to prevent changes from the outside. Instead, we have Themes, which override the view layers in places where we wish to customize the layout.

In Web Store (and in Yii in general), Themes act as "onion layers". If the system finds a theme file for a specific function, it will use it to override the default functionality of the system. If it does not find a page, the system will simply use the default view.
This is why we have a two-step procedure to create a theme, an initial step which does copy all the view files to your theme, but also a cleanup at the end which removes unmodified files and leaves the theme folder with ONLY changed files.

![](http://s25.postimg.org/8gxe8mlq7/removeunchanged.png)

This allows the modified files in your theme to take priority, but other view files revert back to the core view files.

This means in practice, that creating a new theme can be as simple as creating a new CSS file with changes in colours and fonts, in a themes folder (such as /themes/brooklyncopy/css/style.css), because the system will use your custom CSS with the default layout files. If you are wanting to override a specific file without having to copy the entire viewset again, you can always manually copy any file from /core/protected/views and place it in the equivalent folder under your /themes/brooklyncopy/views folder.

You should never end up creating a theme that replaces 100% of the files because many of the files, such as javascript code or very specific pieces, should be unnecessary or pointless to change. Also, any bug fixes that are made to the view files at any point would only be effective if you have NOT copied that particular file within your theme. For that reason, only override what's absolutely necessary and let the system continue to use the defaults in all other cases.

It is also possible to override the layout files in the same way. Just as you duplicate the folder structure for the view files themselves, you can create /themes/brooklyn-modified/views/layouts and place a file such as main.php to override that particular file. As with the other view files, you should only override what is absolutely necessary to do your customizations.

<br/>
### [[Previous|https://github.com/lightspeedretail/webstore/wiki/Custom-Pages]] | [[Next|https://github.com/lightspeedretail/webstore/wiki/Concerning-viewsets]]