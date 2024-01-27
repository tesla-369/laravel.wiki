# In the route files, any URI must be
only connected to controller methods. Putting application logic inside a route file is NOT
allowed
## 
'''laravel
/*Route::get('/', function () {
$viewData = [];
$viewData["title"] = "Home Page - Online Store";
return view('home.index')->with("viewData", $viewData);
});*/
//these up comment is application logic which should be done inside controllers
Route::get('/', 'App \ Http \ Controllers \ HomeController@index')->name("home.index");
Route::get('/', 'App \ Http \ Controllers \ HomeController@index')->name("home.index");
'''