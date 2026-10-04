# Services

This framework is using a service container for providing services.

The list of the services registered by the framework (all of them are `Singleton`):

| Name  | Lifetime | Meaning | Required |
| ------------- | ------------- | ------------- | -------- |
| Config | Singleton | Loads the configuration (`.env`) | |
| ConfigProvider | Singleton | Registers the config keys and calls the code that needs them (for example the database connection) | |
| Autoload | Singleton | Class autoloader with cache | |
| Router | Singleton | This service handling routing | |
| Page | Singleton | For simple draw part of the pages (`<head>`, scripts and styles) | |
| Layout | Singleton | Rendering .view templates | |
| Database | Singleton | Providing connection to database (MySQL, SQLite) | |
| Request | Singleton | Handle requests | |
| Response | Singleton | Handle response | |
| AuthentificatorProvider | Singleton | Holds the `Authentication` (login method, login url), by default the cookie authentication | |
| UserService | Singleton | Handling users like login, register, current | `USE_USERS` |
| LoginThrottle | Singleton | Brute-force protection of the login, it works only when the model `Models\LoginAttempt` exists | `USE_USERS` |
| GlobalErrorHandler | Singleton | Catches all unhandled errors, logs them and shows the error page | `USE_EXCEPTION_HANDLER` |

The column **Required** is the constant that enables the service. Both constants are `true` by default, you can turn the services off when you define the constant **before** the framework is loaded:

```php
define("USE_USERS", false);
define("USE_EXCEPTION_HANDLER", false);
require_once "library.php";
```

_The classes `Cookies`, `Csrf`, `Flash`, `TicketService` and `EmailService` use static methods and `Http` is created with `new Http()`, they are not in the container._

## Lifetime

There is currently this types of lifetime: `Singleton`, `NewInstance` and `LazyLoading`

| Lifetime | Meaning |
| ------------- | ------------- |
| `Singleton` | One instance for the whole request, it is created when the service is requested for the first time |
| `NewInstance` | A new instance is created every time you request the service. This is the default |
| `LazyLoading` | The instance is created when the service is requested. Right now it works like `NewInstance` (the instance is not stored) |

The lifetime is the enum `Lifetime`.

## Registering new service
You can simply register your new service like this

```php
$container = Container::getInstance();

$container->setSingleton(Services\Mailer::class);  // Lifetime::Singleton
$container->set(Services\Cart::class);             // Lifetime::NewInstance
$container->setLazy(Services\Report::class);       // Lifetime::LazyLoading

$container->set(Services\Cache::class, Lifetime::Singleton); // with the lifetime as parameter
```

Register your services before the first time you use them, for example in your `index.php` right after the framework is loaded and before `$router->start()`.

| Method | Definition |
| ------------- | ------------- |
| `set(string $class, Lifetime $lifetime = Lifetime::NewInstance)` | Register the class with the given lifetime |
| `setSingleton(string $class)` | Same as `set` with `Lifetime::Singleton` |
| `setLazy(string $class)` | Same as `set` with `Lifetime::LazyLoading` |

The service is registered by the **class name**. You cannot register an interface and map it to an implementation, register the class directly.

## Obtain service
When you want to get any service just call this

```php
$container = Container::getInstance();
$router = $container->get(Router::class);
```

When the class is not registered the exception `Service not found: ...` is thrown.

## Why?

It's simple, one service is using another service. Because of this you can then have a constructor like this

```php
public function __construct(Router $router) {
   $this->router = $router;
}
```

And the service builder will automatically provide the services that you requested in the constructor.

```php
namespace Services;

class Mailer {
    private Database $database;
    private Router $router;

    public function __construct(Database $database, Router $router) {
        $this->database = $database;
        $this->router = $router;
    }
}

$container->setSingleton(Services\Mailer::class);
$mailer = $container->get(Services\Mailer::class); // Database and Router are injected
```

The same works in the constructor of a [controller](Controller). The services of the framework depend on each other like this:

| Service | Constructor |
| ------------- | ------------- |
| Router | `Layout`, `Request`, `AuthentificatorProvider` |
| Page | `Router` |
| Response | `Request` |
| UserService | `Router`, `AuthentificatorProvider`, `LoginThrottle` |

### Rules for the constructor

- Every parameter that you want to inject must have a **class type** and the class must be **registered** in the container. When it is not, the exception `Service not found` is thrown.
- When you use `get()`, parameters with a simple type (`int`, `string`, ...) are skipped. Use only class types in the constructor, or only simple types with default values.
- Do not create a circular dependency (`A` needs `B` and `B` needs `A`), the container does not detect it.

## Creating objects with parameters

The method `create` creates an object of **any** class (it doesn't have to be registered, and the object is not stored). You can pass your own arguments, the registered services at the **end** of the constructor are injected for you.

```php
class Report {
    public function __construct(string $title, int $year, Database $database) { /* ... */ }
}

$report = $container->create(Report::class, "Sales", 2026);
```

The arguments are used for the parameters in order, only for those that are not injected services. The default values are used for the missing ones.

You can also replace the injected service with your own object, pass it after the other arguments:

```php
$report = $container->create(Report::class, "Sales", 2026, $otherDatabase);
```

_The router uses this method for creating controllers._

## Methods

| Name | Definition |
| ------------- | ------------- |
| `static getInstance(): Container` | The container (one for the whole application) |
| `set`, `setSingleton`, `setLazy` | Register a service |
| `get(string $class)` | Return the service |
| `create(string $class, ...$args)` | Create an object of any class, see above |