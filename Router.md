# Router

Like in every framework we need nice urls, that's what the `Router` service does!

The router takes the path of the current request (relative to the root of your application, without leading and trailing slashes, for example `article/10`), finds the first route that matches it and runs it.

Before the router starts we need to fill it with our route settings and then call `$router->start()`:

```php
$router = Container::getInstance()->get(Router::class);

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

$router->start();
```

When no route matches, nothing happens and the script continues, so you can render your own "404" page.

## Method signature

```php
public function add(
    string $path,
    string|callable|array $handler,
    bool $redirect = false,
    ?Method $method = null,
    ?string $name = null
): void
```

| Parameter | Description |
| ------------- | ------------- |
| `$path` | Url pattern, see [Url pattern](#url-pattern) |
| `$handler` | `string` = classic route, `callable` = functional route, `array` = controller route |
| `$redirect` | When `true` the `$handler` string is the url to redirect to |
| `$method` | HTTP method of the route, used together with `$name` (see [Controller](Controller)) |
| `$name` | Name of the route, see [Named routes](#named-routes-and-generating-urls) |

## Default route
How you can see there, at first we created an empty route that will be active every time someone goes to the root of our page.

## Classic route
The second route begins with the url `/login` and when we go to that page the router sets the `$_GET` parameters like `$_GET["page"] = "login"`

So we know at what page we are.

The handler is a query string (`name=value&name2=value2`). You can read the values from `$_GET`, or with the method `$router->get("page")`, which returns an empty string when the value does not exist.

## Functional route
The next usage is when you just need to call some specific code and then continue the page.

The function receives an array with the variables from the url (empty array when the route has no variables). The variables are **not** copied to `$_GET` for this type of route.

```php
$router->add("hello/<name>", function(array $args) {
    echo "Hello " . htmlspecialchars($args["name"]);
});
```

After the function is called, the router stops searching and `start()` returns.

## Parametric route
But of course sometimes we need dynamic routes that we can create simply like this

```php
$router->add("article-<id=1>", "page=article&id=<id>");
```

Then when we go to page `/article-5` the `$_GET` will contain this data `["page" => "article", "id" => 5]`

Every `<name>` in the handler is replaced with the value from the url.

## Parametric optional route
Not always we need to specify an action in the url because it's default anyway, so we can write it like this

```php
$router->add("article-<id=1>[/<action=view>]", "page=article&id=<id>&action=<action>");
```

Then when we go to page `/article-15` the data will be `["page" => "article", "id" => 15, "action" => ""]`

But we can now go to `/article-15/edit` to for example edit the page and the data will be then `["page" => "article", "id" => 15, "action" => "edit"]`

**The default value in the pattern (`<action=view>`) is not used when the url is matched.** A variable that is not in the url is an empty string in a classic route, so set the default in your code:

```php
$action = $_GET["action"] ?: "view";
```

The default value is used when you generate an url from the route name, see below.

## Url pattern

| Syntax | Description | Example |
| ------------- | ------------- | ------------- |
| `text` | Exact text | `login` |
| `<name>` | Variable, matches one segment (everything except `/`), at least one character | `article/<id>` |
| `<name=default>` | Variable with a default value (used when generating urls) | `article-<id=1>` |
| `[...]` | Optional part | `article[/<action>]` |

- The url is compared **case sensitively** and without the leading and trailing `/`.
- The whole path must match the pattern.
- Variables are strings.

## Controller router

This mini framework supports _controllers_

```php
$router->add("article/<id>", [Controllers\Article::class]);
$router->add("article/edit/<id>", [Controllers\Article::class, "edit"]);
```

You must specify the parameter by array, the first must be the **controller class** and the second is the method in the controller, the default that you don't need to specify is `index`.

You can define the method with a callback, the callback gets all arguments (the variables from the url, `null` for the optional parts that are missing) and is expected to return `string` or `null`

```php
$router->add("unit[<type>]/<action>/<id>", [Controllers\Unit::class, function($args){
    if($args["type"] == null){
        return $args["action"];
    }
    return $args["type"] . $args["action"];
}]);
```

| Url | Called method |
| ------------- | ------------- |
| `/unit/edit/5` | `Unit::edit($id = 5)` |
| `/unitadmin/edit/5` | `Unit::adminedit($id = 5)` |

The variables from the url are copied to `$_GET`, so they are available as the parameters of the action. More about controllers, parameters and attributes is on the [Controller](Controller) page.

_Do not name an action like a global PHP function (for example `log`, `sort`, `count`, `date`, `mail`). The router would call the PHP function instead of your method._

### Attribute routes

Instead of calling `$router->add()` you can define the url directly on the method of the controller with the `#[Route]` attribute:

```php
#[Route("article/<id>", Method::GET, name: "article.detail")]
public function index(int $id) { /* ... */ }
```

These routes are found automatically in the `controllers` folder when the router is created, so they are registered **before** the routes you add with `$router->add()`. See the [Controller](Controller) page.

### Controller / action fallback

```php
$router->addControllerActionFallback(); // <controller>/<action=index>
```

Adds a route which calls the action `<action>` of the controller `<controller>` straight from the url. An unknown controller or action gives `404`. You can use your own pattern, for example `addControllerActionFallback('admin/<controller>/<action>')`.

## Redirect route

When the third parameter is `true`, the handler is not a query string but the url to redirect to (relative to the root of your application):

```php
$router->add("old-page", "new-page", true);
```

## Order of the routes

The first matching route wins.

1. **Attribute routes** (`#[Route]`), sorted by `priority` (higher number first, default `0`) and then by the count of segments (fewer first)
2. **Routes added by `$router->add()`**, in the order you added them

The `priority` is a parameter of the `#[Route]` attribute only, `$router->add()` does not have it.

When more routes can match the same url, give the specific one a higher priority:

```php
#[Route("article/<id>")]
public function detail(int $id) { /* ... */ }

#[Route("article/new", priority: 10)]
public function create() { /* ... */ }
```

Now `/article/new` calls `create()`, and without the priority it could be taken by `article/<id>`.

Routes with the same priority and the same count of segments are ordered by the way they were found in the controller files, do not rely on it.

With `$router->add()` put the specific routes before the general ones:

```php
$router->add("article/new", [Controllers\Article::class, "create"]);
$router->add("article/<id>", [Controllers\Article::class]);
```

_Because the attribute routes are always first, a route added by `$router->add()` can never override an attribute route with a matching url._

## Named routes and generating urls

A route can have a name (`#[Route(name: "...")]`, or the 5th parameter of `add`). Then you can build the url from it:

```php
Router::urlFor("article.detail", ["id" => 5]);   // https://example.com/article/5
$router->generateUrl("article.detail", ["id" => 5]); // article/5
```

In views:

```html
<a href="{route 'article.detail', ['id' => $model['id']}">Detail</a>
```

In controllers:

```php
return $this->redirectToRoute("article.detail", ["id" => 5]);
```

- All the required variables must be in the array, otherwise the exception `No route variant for name ...` is thrown.
- A missing variable with a default value (`<action=view>`) is filled with the default.
- Optional parts `[...]` are removed when they have nothing to print.

Only the routes with the **array** handler (controllers) can have a name.

## Other methods

| Name | Definition |
| ------------- | ------------- |
| `start(): void` | Finds the route that matches the current url and runs it |
| `get(string $name): string` | Value from the classic route (`page=login`), empty string if it does not exist |
| `redirect(string $path): void` | Redirects to the path relative to the root of your application and ends the script |
| `static url(bool $full = false, bool $_request = false): string` | Url of the root of your application (`https://example.com/sub`), without trailing `/`. With `$full` the url of the current request, with `$_request` it contains the query string |
| `static urlFor(string $name, array $params = []): string` | Absolute url of the named route |
| `generateUrl(string $name, array $params = []): string` | Path of the named route |
| `static currentPath(): string` / `getCurrentUrl(): string` | Path of the current request (`article/edit/5`) |
| `tryProcessController(): bool` | Sends the response of the controller action, see [Controller](Controller) |
| `setHttpErrorHandler(?callable $handler)` | Own response for `HttpException` (404, 403, ...), see [Controller](Controller) |
| `dump(): void` | Prints all the routes, which of them matched and with what variables. Useful for debugging |

```php
echo Router::url() . "/login"; // https://example.com/login
```

## Web server

All requests must go to your `index.php`. The router reads the path from the `url` query parameter when the web server provides it, or else from `REQUEST_URI` (nginx, PHP built-in server).

For example with Apache and `.htaccess`:

```
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php?url=$1 [QSA,L]
```

The application can be in a sub-folder, the folder is removed from the path automatically.