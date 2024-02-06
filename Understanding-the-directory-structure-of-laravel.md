NOTE: **Folders**,_files_,|>:folders connected to parent folder,|:files connected to parent folder,|:1st parent folder,||:2nd parent folder etc.
## **app**>**console**> _kernel.php_
Command like `php artisan.serve` can be made manually in _kernel.php_ as required.`php artisan serve` is pre-build command.
### **Exceptions**>_Handler.php_
This file is used to handle exceptions or run time errors,by defining them inside _Handler.php_ file.
### **Http**>**Controllers**> _Controller.php_
Controllers are created inside Controllers folder just like _Controller.php_
### **Middleware**> _Kernel.php_
Middleware plays the role of guide.Without login we can't go to logout URL.Middleware decides whether or not to give access to particular 
routes.In _Kernel.php_ file by default there is configuration of middleware,we can also define middlewares inside this _Kernel.php_ file.
### **Models**>_User.php_
Inside Models folder there is _User.php_ file which represent user table in database.We can also create products tables,categories table etc.
### **Providers**
This folders is used to provide services like _RouteServiceProvider.php_,_AppServiceProvider.php_,_BroadCastServiceProvider.php_,
_EventServiceProvider.php_ etc.
## **bootstrap**>_app.php_|>**cache**
Bootstrap means to start any application or work quickly .This folders contains files to help speedup the laravel applications
### **config**
This config folder contains configuration files._app.php_,_auth.php_,_cache.php_,_hashing.php_,_logging.php_,_mail.php_,_broadcating.php_,
_queue.php_etc.
## **database**|>**factories**>_UserFactory.php_|>**migrations**|>**seeders**
## **public**>_index.php_ |robots.txt
index.php is file of application which loads first and robots.txt is SEO related file.
## **resources**|>**css**>_app.css_|>**js>*1._app.js_2._bootstrap.js_**|>**views**>_welcome.blade.php_
resources also contains language folder which contains language file because in laravel we can make mult-language applications.
views folder contains directories like Frontend,Admin etc.
## **routes**|_api.php_,|_channels.php_,|_console.php_,|_web.php_
_api.php_handles routes of api.
_web.php_ shows routes after '/' in URL's.for example;
`Route:get('/',function(){
   return view('welcome');
});`
_channels.php_ is used for broadcast.
## **storage**|>**app**|>**framework**|>**logs**
## **tests**
This folder is used for advance cases,developers level use to write tests.
## **vendor**
This folder provides packages.
# .env
This env setting is used to setup environment for the website.This is important setting.
# _composer.json_
This json file stores information about the framework,laravel package version.
# _webpack.mix.js_
This .js file is used when we integrate react with laravel.
# _server.php_
This files tells in which directory the app runs.
# **README.md**
Opinion file which contains details about about made easy for others (developers,non developers) to understand.



