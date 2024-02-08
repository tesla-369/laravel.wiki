#### Naming conflicts
There can occur naming conflict in code for eg:Naming conflict can occur between _resources/views/home/index.blade.php_ file and _ResourceServiceProvider.php_ file
in web.php file there is

`Route::post('/home', [HomeController::class, 'home'])->name('home');`

and in _ResourceServiceProvider.php_ there is 
 
`public const HOME = '/home';`
THis will create a conflict since url route is **/home** and public const HOME is also **/home**.
THe correct code should be
 `Route::post('/redirect', [HomeController::class, 'home'])->name('home');` and `public const HOME = '/redirect';`

###  `<div class="collapse" id="ui-basic">`
this "ui-basic" helps button open categories for eg;if i click Products option it will shows 1.AddProducts 2.ShowProducts .

### creating controllers,models and tables
1.`php artisan make:controller controllername`
2.`php artisan make:model modelname`
3.`php artisan make:migration create_tablename_table`
`php artisan migrate`

only after `php artisan migrate` table will be created in database



