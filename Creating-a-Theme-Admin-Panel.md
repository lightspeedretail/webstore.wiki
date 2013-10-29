###Introduction

Beginning with Web Store 3.1, individual themes can have their own admin panel page. This allows theme designers to offer choices within Admin Panel that can affect layout, coloring, or other features. This guide will walk you through the process of creating a theme panel.

###Sample panel

Below is a sample admin panel we have made.

<img src="http://cdn.lightspeedretail.com/webstore/github/themepanelexample.png">

Simply put, a panel is simply a list of choices you provide the shop owner to make changes to the theme. Choices can be designed as On/Off switches, dropdowns with a number of choices, a radio button list, or a free form entry blank. The panel is simply an HTML form, so any controls you are used to using within a typical web page can be placed here.

Choices can also be made using other information from Web Store. For example, our new Image Gallery can be used to choice a photo from the users own library. Or even use a Color Picker Control, detailed in the separate guide [[Using a Color Picker within a Theme Admin Panel|https://github.com/lightspeedretail/webstore/wiki/Colorpicker]] to allow a user to choose an RGB value.

For any value that the user has chosen, you can use these defined values in the logic of your form. This can include basic if/then logic, or passing a value as part of a URL. We will detail examples of these further in this guide.
 
###Structure

<img src="http://cdn.lightspeedretail.com/webstore/github/themeform.png">

Every theme will have a file that makes up the AdminForm. This file contains your custom panel, as well as basic information about your theme including its name, version number, and options that affect how the theme operates.

This file is technically called a <strong>class file</strong>, a definition of how the theme operates. Don't worry if you're not strong with PHP, we can provide assistance and we also have a tool to help generate this file for first-time theme developers. You can always start with an AdminForm that's a copy of another theme (especially the Brooklyn theme), to save time.


(draft in progress)