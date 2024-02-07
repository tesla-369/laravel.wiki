
#### create new Laravel projects by globally installing [the Laravel installer](https://github.com/laravel/installer) via Composer:
`composer global require laravel/installer:^5.4`
`laravel new shopping-app`
if u get problem"**laravel command not found"**

1.`export PATH="$PATH:$HOME/.config/composer/vendor/bin"`

if the laravel is already inside right path then
`laravel new shopping-app`
### After creating the project shopping-app
create a user table in database `php artisan make:migration add_usertype_to_create_users_table --table=users\n`
`php artisan migrate`
Then create home controller

`php artisan make:controller HomeController`






