This mini framework support controllers for easy page making

This is example of the controller class

**Every controller must be placed inside "controllers" folder!**

```php
<?php
namespace Controllers;

class Article extends \Controller {
    private \UserService $userService;

    public function ___construct(\UserService $userService) {
        $this->userService = $userService;        
    }

    public function index(int $id) {
        $article = \Models\Article::findById($id);
        return $this->view("index", ["id" => $id, "article" => $article]);
    }

    public function apiTest() {
        return $this->json(["hello" => "article"]);
    }
}
```

In the ____construct_ method you can get all the registered class by inject

Then you can define any action by method default action of the controller is index

Then you can just simply add this route

```php
$router->add("article/<id>", [Controllers\Article::class]);
```

And when you go to "_article/10_" then the method index with `$id = 10` will be called

| Source   	| Priority 	|                                   	|
|----------	|----------	|-----------------------------------	|
| $_GET    	| 1        	| Variable from url query "?page=1" 	|
| $_POST   	| 2        	| Variable from post "forms"        	|
| $_SERVER 	| 3        	| Server variables                  	|
| $_FILES  	| 4        	| Sended file                       	|
| default  	| 5        	| Default variable if specified     	|

## function view($name, $model = null, $clearContent = false)

With this method you can render "_view_" with given model

_if you set `$clearContent` to `true` it will clear content before render of the layout like `component` method_

```php
return $this->view("index", ["id" => $id, "article" => $article]);
```

## function json(mixed $object)

With this method you can return json as response

**This method will clean the page and render only the provided json**

```php
return $this->json(["hello" => "article"]);
```

## function component($name, $model = null)

This method work like `view` method, but it will clear content before render the view soo you can use it for partial view with ajax for example

## How to process the controller

When you want to process the controller action you must call `$router->tryProcessController()`

This method return `false` if no controller action is provided

Then you can simply do this

```php
echo "<body>";
if(!$router->tryProcessController()) {
   echo "No controller was called";
}
echo "</body>";
```