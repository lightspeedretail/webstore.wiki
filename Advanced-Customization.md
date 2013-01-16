# Advanced Customization of WebStore 2.x

## Background

Web Store 2.0 is written using <a href="http://www.qcodo.com">QCodo</a> PHP5 web application framework . It follows the MVC (Model-View- Controller) application methodology and PHP5’s Object Oriented programming features.

## Skill Requirements for Coding in Web Store 2.0

Advanced knowledge of PHP5 Understanding of Object-Orientated programming, class inheritance, method overloading Javascript and jQuery CSS3 HTML

# Reference Sites
* <a href="http://www.php.net">www.php.net</a>
* <a href="http://www.qcodo.com">www.qcodo.com</a>
* <a href="http://api.qcodo.com">www.php.net</a>
* <a href="http://examples.qcodo.com">examples.qcodo.com</a>
* <a href="http://jquery.com">jquery.com</a>
* <a href="http://forums.xsilva.net">forums.xsilva.net</a>

## Background

WebStore has been designed using the Object Oriented model to allow programmers to expand the functionality of the program. Although you can make modifications to any file, we highly recommend that you modify following our recommendations on file placement and program structure. If you make modifications to WebStore's core files, it can prevent you from upgrading to future versions without overwriting your customizations. If you have any questions about our recommendations, please contact Xsilva or post on the <a href="http://forums.xsilva.net/viewforum.php?f=33">Programming Forums</a>.

## Directory Structure

Below is a basic description of system files and folders. The source code itself contains additional phpDoc notes and instructions within the files beyond the basic descriptions found here.

### From top level (additional breakdown follows)

<table>
	<tr><td><b>Folder</b></td><td><b>Notes</b></td></tr>
	<tr><td>assets</td><td>Images, CSS and Javascript used by Qcodo MVC (not WebStore specific)</td></tr>
	<tr><td>custom_includes</td><td>Folder for your custom programming. For examples on how to use this folder, see an example product at [[https://github.com/lightspeedretail/webstore/wiki/Creating-a-custom-controller]]</td></tr>
	<tr><td>db_backup</td><td>Backup files from performing WebStore database backup</td></tr>
	<tr><td>favicon.ico</td><td></td></tr>
	<tr><td>includes</td><td>WebStore and Qcodo core CRUD functionality and data classes. Also contains created configuration files</td></tr>
	<tr><td>index.html</td><td>Redirect to index.php</td></tr>
	<tr><td>index.php</td><td>Index file, do not modify directly.</td></tr>
	<tr><td>install.php</td><td>Installer script. Is it not necessary to delete this file after installation.</td></tr>
	<tr><td>photos</td><td>Writable folder for product photos, also store header image</td></tr>
	<tr><td>templates</td><td>Shipping and custom templates folder</td></tr>
	<tr><td>verify-img.php</td><td>Captcha template</td></tr>
	<tr><td>xls_admin.php</td><td>Called by Web Admin panel</td></tr>
	<tr><td>xls_ajax_search.php</td><td>Called by AJAX searching mechanisms.</td></tr>
	<tr><td>xls_image_upload.php</td><td>Called by LightSpeed uploader for uploading photos.</td></tr>
	<tr><td>xls_jumper.php</td><td>Used by payment modules that redirect offsite (i.e. Paypal, Authorize.net Simple)</td></tr>
	<tr><td>xls_payment_capture.php</td><td>Called by payment processors</td></tr>
	<tr><td>xls_soap.php</td><td>Called by xls_ws_service.</td></tr>
	<tr><td>xls_ws_service.php</td><td>Called by LightSpeed uploader.</td></tr>
	<tr><td>xlsws_includes</td><td>WebStore logic files. Use these files as a guide for overloading the functions in custom_includes, but we highly recommend not making direct modifications.</td></tr>
</table>

## Code Execution

Everything in Web Store 2.0 executes via index.php as far as visitors and customers are concerned. index.php works based on GET parameters and directs requests to files in custom_includes/xlsws_includes folder.

* search=[Search term] - goes to searchresults.php
* xlspg=[file name]	- executes given filename in custom_includes or xlsws_includes. If the given file name (parameter is without the .php extension but file searched is with .php) is found in custom_includes folder it will take precendence over xlsws_includes folder.
* product=[Product code] – dispatch to product.php in custom_includes or xlsws_includes folder)
* customer_register= - Customer registration page 
* family=[Family name] – Show family page 
* cpage=[page key] – display custom page using custom_page.php


Files in xlsws_includes folder will include other modules like sidebars, shipping and payment gateways as required. Finally, it will render generated controls and components using defined template in templates directory.


## Reserved Namespace

Xsilva reserves the right to modify or change any function, class, file or directory names prefixed with xls, _xls , xlsws. Please refrain from using these names.


## Global Variables

Global variables are not used in Web Store 2.0 extensively. There are only two global variables that are exclusive to Web Store 2.0

* $customer holds the current logged in customer 
* $XLSWS_VARS is a combination of $_GET and $_POST

## Stack Functions

Since session maintenance of variables can be quite hectic, Web Store 2.0 uses a stack variable system which is maintained across page requests.

* _xls_stack_add(VariableName , Value) : Will save Value under VariableName in the stack. You can keep calling this function with the same VariableName to keep adding more values on top of the old one
* _xls_stack_get(VariableName) : will return the last added value under VariableName 
* _xls_stack_pop(VariableName) : will return the last added value under VariableName and remove it from the top of the stack.

## Debugging

For quick debugging and step logging, please use function _xls_log(object or string or array as paramaeter). _xls_log will accept a single variable of any type. And it will print it in Apache’s error log or wherever PHP’s error logging is done. It will also insert this in the database for viewing by Admin Panel system logs. 
