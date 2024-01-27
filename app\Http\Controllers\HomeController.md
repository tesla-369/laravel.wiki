## The below format is technically correct but not clean code
```php
public function about()
{
$data1 = "About us - Online Store";
$data2 = "About us";
$description = "This is an about page ...";
$author = "Developed by: Your Name";
return view('home.about')->with("title", $data1)
->with("subtitle", $data2)
->with("description", $description)
->with("author", $author);
}
```
Here we have three problems.
• Variable naming is a mess. Using names such as data1 or data2 is horrible, it says nothing. Instead of that,
we can use title and subtitle .
• We have many with methods chained. Imagine if we have 20 variables to pass to the view. We don’t have
consistency. We send each variable to the view one by one, but we only pass one array variable to the view in
the index method. We prefer the index method strategy as we will see it next.
• Finally, we have a blank line before the ending of the curly bracket. We need to define a consistent coding
style guide.
## correct format(clean code is:) should be
```php
 public function about()
    {
    $viewData = [];
    $viewData["title"] = "About us - Online Store";
    $viewData["subtitle"] = "About us";
    $viewData["description"] = "This is an about page ...";
    $viewData["author"] = "Developed by: Your Name";
    return view('home.about')->with("viewData", $viewData);
    }
```