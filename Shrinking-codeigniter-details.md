STATUS: This is still work in progress

The code for this article can be found here: https://github.com/colmsjo/wip/tree/master/Shrinking_CodeIgniter

I like to understand the detais in what's going on when developing new stuff. PHP is excellent in itself but some framework is handy in most cases. All frameworks have a learning curve though and I havent't found any good alternative where you just do a simple include (like in the old good C coding days). When for instance using Yii and CodeIgniter you are assumed to put your code in in some directory inheriting some class and you don't have control of how this code actualluy get's executed.

Here I'll try to only pull the files actually used out of the CodeIgniter framework. The purpose is to make sure I have a good understanding of what's going on.

This is the license of CodeIgniter: http://codeigniter.com/user_guide/license.html

Steps for example 1 (See the result in the directory example1):
* Create a directory for the new PHP application, I'll call it example1 here
* Start with downloading the latest version of CodeIgniter - http://codeigniter.com/downloads/ (or clone from github https://github.com/EllisLab/CodeIgniter)
* Copy index.php from the root CodeIgniter directory to exmaple1
* Open the index.php file and have a look. Spend a little time and make sure you understand what's going on (it's fairly straightforward). At the end there's a include of CodeIgniter.php
* Create the folder structure system/code and copy CodeIgniter.php into it
* Open the file CodeIgniter.php and have a look. This one is more complicated. My plan is to clean it up and only use the parts I really need.
* Line 51 (in version 2.1.2) of CodeIgniter.php has the following include, require(BASEPATH.'core/Common.php'). We'll take Common.php since has functions for error management and logging. 
* Copy core/Common.php and also core/Exceptions.php
* Open core/Common.php and have a look. On line 349 is the function log_message defined. CI_Log in libraries/Log.php is loaded using the function load_class. Let's take this file as well, it will probably come in hande sooner or later.
* Create the directory libraries in system, e.g. example1/system/libraries. Copy Log.php into this new directory.
* There is the file Unit_test.php in libraries. We need a good unit testing tool so let's take this file also.

Try to run index.php from command line:
```
php index.php
```

You'll get an error complaining about the paths.

Next steps. You can try to run index.php after each step to see what's going on:

 * Change $application_folder to '.' in index.php 
 * create the folder config and copy the file application/config/constants.php into it
 * copy the file application/config/config.php into the folder config
