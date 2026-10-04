# Controller

This mini framework supports controllers for easy page making.

**Every controller must be placed inside the "controllers" folder!** Sub-folders are supported too, `controllers/admin/users.php` holds the class `Controllers\Admin\Users`.

The file name must be **lowercase** (`controllers/article.php`), because the autoloader looks for the lowercased path of the class.

This is an example of the controller class:

```php
<?php
namespace Controllers;

use Method;
use Route;

class Article extends \Controller {
    private \UserService $userService;

    public function __construct(\UserService $userService) {
        $this->userService = $userService;
    }

    #[Route("article/<id>", Method::GET, name: "article.detail")]
    public function index(int $id) {
        $article = \Models\Article::findById($id);
        return $this->view("index", ["id" => $id, "article" => $article]);
    }

    #[Route("apitest")]
    public function apiTest() {
        return $this->json(["hello" => "article"]);
    }
}
```

In the `__construct` method you can get all the registered classes by inject (see [Constructor injection](#constructor-injection)).

Then you can define any action by a public method, the default action of the controller is `index`.

And when you go to "_article/10_" then the method `index` with `$id = 10` will be called.

## Constructor injection

The controller is created by the `Container`. Every parameter of the constructor must be a class registered in the container, and it is injected for you:

```php
$container = Container::getInstance();
$container->setSingleton(\Services\Mailer::class); // one instance for the whole request
$container->set(\Services\Cart::class);            // new instance every time
$container->setLazy(\Services\Report::class);      // created when it is used for the first time
```

Services registered by the framework itself (for example `Router`, `Request`, `Response`, `Database`, `Layout`, `Page`, `UserService`) can be injected right away.

_When a parameter is not a registered class, the controller cannot be created and an exception `Missing value for parameter` is thrown._

## Defining routes

There are three ways how to connect an url with a controller action.

### 1. The Route attribute

Add the `#[Route]` attribute to a public method. The controllers are discovered automatically, you don't need to register anything.

```php
#[Route(string $path, Method $method = Method::UNKNOWN, int $priority = 0, ?string $name = null)]
```

| Parameter | Description |
| ------------- | ------------- |
| `$path` | Url pattern, for example `article/<id>` |
| `$method` | Required HTTP method (`Method::GET`, `POST`, `PUT`, `DELETE`, `HEAD`). With `Method::UNKNOWN` any method is accepted |
| `$priority` | Routes with a higher priority are matched first. Routes with the same priority are ordered by the count of segments (fewer segments first) |
| `$name` | Name of the route, used for generating urls (`Router::urlFor`, `{route 'name'}` in views, `redirectToRoute`) |

You can use more `#[Route]` attributes on one method.

```php
#[Route("article/<id>", Method::GET, name: "article.edit")]
public function edit(\Models\Article $article) {
    return $this->view(["article" => $article]);
}

#[Route("article/<id>", Method::POST, name: "article.edit")]
public function save(\Models\Article $article, string $title) {
    // ...
    return $this->redirectToRoute("article.detail", ["id" => $article->id]);
}
```

When two routes have the same path and the request method does not match the first one, the router looks for another action with the **same route name** and the method of the request. So give both actions the same `name`.

_The routes found from the attributes are cached in `routes.cache.json`. The cache is refreshed automatically when any controller file changes, and it is not used when the `DEBUG` constant is defined._

### 2. Manual registration

```php
$router->add("article/<id>", [Controllers\Article::class]);
$router->add("article/<id>/edit", [Controllers\Article::class, "edit"]);
```

When the method is not specified, `index` is used. The prefix `Controllers\` is added automatically when it is missing, so you can write `[Article::class]` too.

The method signature is `add(string $path, string|callable|array $handler, bool $redirect = false, ?Method $method = null, ?string $name = null)`.

### 3. Controller / action fallback

```php
$router->addControllerActionFallback(); // <controller>/<action=index>
```

Every url like `article/edit` will call the action `edit` of the controller `Article`. An unknown controller or action gives `404`.

### Url pattern

| Syntax | Description | Example |
| ------------- | ------------- | ------------- |
| `<name>` | Required variable, matches one segment (everything except `/`) | `article/<id>` |
| `[...]` | Optional part | `article[/<id>]` |
| `<name=default>` | Default value, it is used when the url is generated from the route name | `page/<number=1>` |

The variables from the url are copied to `$_GET`, so they are available as the parameters of the action.

## Actions

Action is every **public** method of the controller except:

- methods starting with `__`
- methods with the same name as a method of the base `Controller` class (`view`, `json`, `component`, `continue`, `redirect`, `redirectToRoute`, `abort`)

An action **must return** a response created by one of the methods below. When it returns nothing, `ControllerReturnedNullException` is thrown. If you want to skip any response, return `$this->continue()`.

### Action parameters

The parameters of the action are filled by the name of the parameter, in this order:

| Source   	| Priority 	|                                   	|
|----------	|----------	|-----------------------------------	|
| $_GET    	| 1        	| Variable from url query "?page=1" and variables from the route pattern |
| $_POST   	| 2        	| Variable from post "forms"        	|
| $_SERVER 	| 3        	| Server variables                  	|
| $_FILES  	| 4        	| Sended file                       	|
| default  	| 5        	| Default variable if specified     	|

When no source has the value and the parameter has no default value, an exception `Missing value for parameter` is thrown. So every parameter that can be missing (for example from an optional `[/<id>]` part of the url) must have a default value.

_The values from the sources are strings, PHP converts them to the type of the parameter (`int $id`) like on every other call._

```php
#[Route("articles[/<page>]")]
public function list(int $page = 1, string $search = "") {
    // /articles        -> $page = 1
    // /articles/3      -> $page = 3
    // /articles?search=php -> $search = "php"
}
```

### Model binding

When the type of the parameter is a class extending `Model`, the model is loaded for you by `Model::findById()`.

```php
#[Route("article/<id>")]
public function detail(\Models\Article $article) {
    return $this->view(["article" => $article]);
}
```

- The id is taken from the variable with the name of the parameter (`$article`), from `$_GET` or `$_POST`.
- When the action has only **one** model parameter, the variable `id` is used as a fallback (like in the example above).
- When the model does not exist, `ModelNotFoundException` (`404`) is thrown.
- When the id is missing, the default value is used, or `null` for a nullable parameter. Otherwise an exception is thrown.

## function view($name = null, $model = null, $clearContent = false)

With this method you can render "_view_" with the given model

```php
return $this->view("index", ["id" => $id, "article" => $article]);
```

The view file is searched in this order:

1. `/views/{controller}/{name}.view` - for `Controllers\Article` it is `/views/article/index.view`, for `Controllers\Admin\Users` it is `/views/admin/users/index.view`
2. `/views/{name}.view`

When you don't specify the name, the name of the action is used. So you can write only the model:

```php
public function detail(int $id) {
    return $this->view(["id" => $id]); // renders detail.view
}
```

The model is available in the view as `$model`, see the [Layout](Layout) page.

_if you set `$clearContent` to `true` it will clear content before render of the layout like `component` method_

## function json(mixed $object)

With this method you can return json as response

**This method will clean the page and render only the provided json**

```php
return $this->json(["hello" => "article"]);
```

The response has the header `Content-Type: application/json` and the script ends after it is sent.

## function component($name = null, $model = null)

This method works like the `view` method, but it will clear the content before the render of the view and the script ends after it, so you can use it for a partial view with ajax for example.

```php
return $this->component("rows", ["items" => $items]);
```

## function redirect(string $url)

Redirect to the url. The `$url` is relative to the root of your application (it is appended to `Router::url()`).

```php
return $this->redirect("article/10");
```

## function redirectToRoute(string $routeName, array $params = [])

Redirect to the route with the given name. The route variables are filled from `$params`.

```php
return $this->redirectToRoute("article.detail", ["id" => 10]);
```

## function continue()

The action does not return any response. The page continues to render as usual and `tryProcessController()` returns `false`.

## function abort(int $status, string $message = ""): never

Stops the action with an HTTP error, see [Errors](#errors).

```php
$this->abort(404, "Article not found");
```

## Attributes

| Attribute | Target | Description |
| ------------- | ------------- | ------------- |
| `#[Route(...)]` | method | Defines the url of the action, see above |
| `#[RequireMethod(Method::POST)]` | method | The action can be called only by this HTTP method, otherwise `405 Method Not Allowed`. Use it when you don't need a `Route` |
| `#[AllowAnonymous]` | class, method | The action can be opened without login |
| `#[Authorize(int $level = 1)]` | class, method | The signed-in user must have at least this permission level. A method attribute overrides the class one |
| `#[SkipCsrf]` | class, method | Turns off the CSRF check |

### Authentication

When the authentication is required (the config `AUTH_REQUIRED`, it is `true` when you configure `AUTH_TYPE`), then **every action requires a logged user** unless the controller or the action has `#[AllowAnonymous]`.

An anonymous visitor is redirected to `AUTH_URL` (default `login/`), or gets the json `{"status": "need_login"}` with the status `401` when it is a json request.

```php
#[AllowAnonymous]
class Login extends \Controller { /* ... */ }

#[Authorize(level: 5)]
class Admin extends \Controller { /* ... */ }
```

A signed-in user without the needed level gets `403`. `#[Authorize]` needs `USE_USERS` to be enabled.

### CSRF

Every request other than `GET`, `HEAD` and `OPTIONS` must contain a valid CSRF token. Put `{csrf}` to your form, or send the token in the `X-CSRF-Token` header. The check is skipped when:

- the action or its controller has `#[SkipCsrf]`
- the body of the request is json (`Content-Type: application/json`)
- the constant `CSRF_PROTECTION` is defined as `false`

## How to process the controller

The controller is processed in two steps:

1. `$router->start()` finds the route and **calls the action** (the parameters are resolved, attributes checked).
2. `$router->tryProcessController()` **sends the response** of the action (renders the view, prints the json or redirects).

When you want to render the result of the action, you must call `$router->tryProcessController()`

This method returns `false` if no controller action is provided (no route matched or the action returned `continue()`)

Then you can simply do this

```php
$router->start();

echo "<body>";
if(!$router->tryProcessController()) {
   echo "No controller was called";
}
echo "</body>";
```

The view is rendered at the place where you call `tryProcessController()`. The `json`, `component` and `view` with `$clearContent = true` clear everything printed before and end the script after the response, so the surrounding page is not shown.

With `$router->rendersPage()` you can check if the matched action creates a full page. It returns `false` for json, redirects and components, so you can skip the page shell (menu, flash messages, ...) for them.

## Errors

When an action throws `HttpException` (or you call `abort()`), the router answers with the status code and a plain text message, or a json `{"status": "error", "code": 404, "message": "..."}` when the request is a json request.

| Status | When |
| ------------- | ------------- |
| `401` | Not signed in (`#[Authorize]`) |
| `403` | Missing permission level, or invalid CSRF token |
| `404` | Model not found, unknown controller or action (fallback route) |
| `405` | Wrong HTTP method (`#[Route]` / `#[RequireMethod]`) |

You can replace the default response with your own page:

```php
$router->setHttpErrorHandler(function(HttpException $e) {
    http_response_code($e->getStatus());
    echo "<h1>Error " . $e->getStatus() . "</h1>";
    exit();
});
```

The handler must send the whole response and exit, otherwise the request continues like if no route matched.