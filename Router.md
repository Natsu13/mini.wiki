Like in every framework we need nice url, that's what service Router do!

Before router start we need to fill it with our router settings

```php
$router->add("", "page=index");
$router->add("login", "page=login");
$router->add("logout", function($args) use($userService, $router) {
    $userService->logout();
    $router->redirect("/");
});
$router->add("article/<id>", [Controllers\Article::class]);
$router->add("unit[<type>]/<action>/<id>", [Controllers\Unit::class, function($args){
    if($args["type"] == null){
        return $args["action"];
    }
    return $args["type"] . $args["action"];
}]);
```

## Default route
How you can see there, at first we created empty route that will be active every time someone go to root of our page

## Classic route
The second route degin url `/login` and when we go to that page the router set the `$_GET` parameters like `$_GET["page"] = "login"`

So we know at what page we are

## Functional route
The last usage is when you just need to call some specific code and then continue the page.

## Parametric route
But of course sometimes we need dynamic routes that we can create simply like this

```php
$router->add("article-<id=1>", "page=article&id=<id>");
```

Then when we go to page `/article-5` the `$_GET` will contains this data `["page" => "article", "id" => 5]`

## Parametric optional route
Not always we need to specify action in url because it's default anyway so we can write it like this

```php
$router->add("article-<id=1>[/<action=view>]", "page=article&id=<id>&action=<action>");
```

Then when we go to page `/article-5` the data will be `["page" => "article", "id" => 5, "action" => "view"]`

But we can now go to `/article-15/edit` to for example edit the page and the data will be then `["page" => "article", "id" => 5, "action" => "edit"]`

## Controller router

This mini framework support _controllers_

```php
$router->add("article/<id>", [Controllers\Article::class]);
$router->add("article/edit/<id>", [Controllers\Article::class, "edit"]);
```

You must speficy the parametr by array first must be **controller class** and the second is method in the controller default that you dont need to specify is `index`

You can define the method with callback, the callback get all arguments and is expected to return `string` or `null`