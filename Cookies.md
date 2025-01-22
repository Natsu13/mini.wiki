This service is for better cookies manipulation and security

Examples:
```php
Cookies::set( array("name" => "test", "permision" => "admin"), "+24 hour", false );
Cookies::set( array("name", "permision"), array("test", "admin"), "+24 hour" );
Cookies::set( array("name", "permision"), "admin", "+24 hour" );
Cookies::set( "name", "test", "+24 hour" );
```

## set($name, $value = 1, $time = "+1 hour"): bool
How you can see in example, this method can be used for create one, or multiple cookies at one time

## delete($name): bool
This method can delete one or multiple cookies at one time

Examples:

```php
Cookies::delete("name");
Cookies::delete(["name", "permision"]);
```

## exists($name): bool
Return true if cookie with `$name` exists

## security_check($name): bool
Check if the security cookies exists and is valid

With every created cookies the security cookies will be created, then when someone try to change value of the cookie it will not work

## security_get($name): array | bool
Get the security information about the cookie like hash, date of creating and url

## security_delete()
Remove the security cookies that dont have parent cookies

## create_ifnotExists($name, $value = "", $time = "+1 hour"): bool
Create cookie if the cooki not exists

