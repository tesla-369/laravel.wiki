# PHP_CodeSniffer
PHP_CodeSniffer is a set of two PHP scripts. The phpcs script tokenizes PHP, JavaScript, and CSS files to detect
violations based on a defined coding standard. The phpcbf script automatically corrects coding standard violations.
PHP_CodeSniffer is an essential development tool that ensures your code remains clean and consistent
# Installing and configuring PHP_CodeSniffer
```composer require --dev squizlabs/php_codesniffer```

The previous command installs the PHP_CodeSniffer library in our composer.json file, which downloads and
extracts the library files in the vendor folder.
We will apply a quick configuration of PHP_CodeSniffer. In the project root directory, create a new file phpcs.xml
and fill it with the following code.
Add Entire Code
```html
<?xml version="1.0"?>
<ruleset name="PHP_CodeSniffer">
<description>The coding standard for the Online Store project</description>
<rule ref="PSR2"/>
<file>app/</file>
<file>config/</file>
<file>database/</file>
<file>routes/</file>
<exclude-pattern>*/migrations/*</exclude-pattern>
</ruleset>
```
This file establishes that PHP_CodeSniffer will use PSR-2 as the coding style standard. It also defines that when
we run PHP_CodeSniffer, it will find errors in the app/* , config/* , database/* , and routes/* folders. We
exclude locations that include a migrations folder.
# Running PHP_CodeSniffer
In the Terminal, go to the project directory, and execute the following:
Execute in Terminal
```
./vendor/bin/phpcs
```
The previous command executes PHP_CodeSniffer based on the custom configuration defined in the phpcs.xml file
Our case showed 17 errors, all with an “X” mark, which means that PHP_CodeSniffer can handle
them and fix them (if you want). Some of those errors are related to spaces, indentation, and rules defined in the
PSR2 coding style guide. For example, there was an annoying blank line at the end of the about method of the
HomeController (before the curly brace closing). So, PHP_CodeSniffer marked it as an error.

To automatically fix it, we need to execute the PHP_CodeSniffer phpcbf file with the following command 
Execute in Terminal
```
./vendor/bin/phpcbf
```
# Final Remarks
• There are other tools that you can use to extend the PHP_CodeSniffer capabilities. For example, Larastan.
Larastan is a static analysis tool for Laravel Projects (https://github.com/nunomaduro/larastan), this tool even
discovers bugs in your code without running it.
• PHP_CodeSniffer does not work well with blade files. A formatting Visual Studio Code plugin called Format
HTML in PHP can help you to format your Blade views.
• PHP_CodeSniffer does not automatically fix all errors. For example, there is a standard of using camelCase
coding style to name methods. If you change the HomeController about method to About ,
PHP_CodeSniffer will mark that error, but it won’t fix it automatically. You must fix this error manually.


