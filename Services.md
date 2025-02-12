This framework using service container for providing service

The list of the available services
| Name  | Lifetim | Meaning | Required |
| ------------- | ------------- | ------------- | -------- |
| Router | Singleton | This service handling routing  | |
| Page | Singleton | For simple draw part of the pages  | |
| Layout | Singleton | Rendering .view templates | |
| Database | Singleton | Providing connection to database | |
| UserService | Singleton | Handling users like login, register, current | USE_USERS |
| Request | Singleton  | Handle requests | |
| Response| Singleton  | Handle response | |

There is currently this types of lifetime: Singleton, NewInstance and LazyLoading

## Registering new service
You can simply register your new service like this

```php
$container->setSingleton(Router::class);
```

## Obtain service
When you want get any service just call this

```php
$container = Container::getInstance();
$router = $container->get(Router::class);
```

## Why?

It's simple one service using another service because this you can then have contructor like this

```php
public function __construct(Router $router) {
   $this->router = $router;
}
```

And the service builder will automaticly provide the services tha you requested in constructor
