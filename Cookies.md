# Cookies

This service is for better cookies manipulation and security.

Every cookie created by this service gets a companion **security cookie** with a signature (HMAC-SHA256), so you can check that nobody changed the value in the browser.

Examples:
```php
Cookies::set( array("name" => "test", "permision" => "admin"), "+24 hour", false );
Cookies::set( array("name", "permision"), array("test", "admin"), "+24 hour" );
Cookies::set( array("name", "permision"), "admin", "+24 hour" );
Cookies::set( "name", "test", "+24 hour" );
```

All methods are static. Because cookies are sent in the HTTP headers, you must call `set` and `delete` **before** any output is sent to the browser.

## Cookie options

Every cookie (and its security cookie) is created with these options:

| Option | Value |
| ------------- | ------------- |
| `path` | `/` |
| `secure` | `true` when the request is on HTTPS (`Request::isHttps()`) |
| `httponly` | `true`, the cookie cannot be read from JavaScript |
| `samesite` | `Lax` |

## set($name, $value = 1, $time = "+1 hour"): bool
How you can see in the examples, this method can be used to create one, or multiple cookies at one time.

| Call | Result |
| ------------- | ------------- |
| `set("name", "test", "+24 hour")` | One cookie |
| `set(["a", "b"], ["1", "2"], "+24 hour")` | Multiple cookies, every name gets the value with the same index |
| `set(["a", "b"], "1", "+24 hour")` | Multiple cookies with the same value |
| `set(["a" => "1", "b" => "2"], "+24 hour", false)` | Multiple cookies from key value pairs, the second parameter is the time |

The `$value` is always converted to a string.

### The `$time` parameter

| Type | Meaning | Example |
| ------------- | ------------- | ------------- |
| `string` | Any expression supported by `strtotime()` | `"+1 day"`, `"+24 hour"` |
| `int` | Number of seconds from now | `3600` |
| `0` | Session cookie, it is deleted when the browser is closed | `0` |
| negative `int` or string starting with `-` | The cookie is **deleted** | `"-1 hour"` |

When the string is not a valid expression, an `InvalidArgumentException` is thrown.

The method also writes the value to `$_COOKIE`, so you can read the cookie immediately in the same request.

```php
Cookies::set("lang", "en", "+30 day");
Cookies::set("visit", "1", 0);      // until the browser closes
Cookies::set("token", "abc", 600);  // 10 minutes
```

The method returns `true`, only when you delete one cookie with a negative `$time` it returns `false`.

### Security cookie

With every created cookie the security cookie `SECURITY_<name>` is created too. Its value is:

```
<hash>;;<time of creating>;;<url>
```

The `hash` is `HMAC-SHA256(name|value)` signed with a secret key. Then when someone tries to change the value of the cookie, the check will fail. See `security_check`.

_The value of the cookie is **not** encrypted, the user can still read it. The signature only protects it against changing._

## delete($name): bool
This method can delete one or multiple cookies at one time. It removes the cookie, the security cookie and the value in `$_COOKIE`.

Examples:

```php
Cookies::delete("name");
Cookies::delete(["name", "permision"]);
```

_When you delete one cookie by name, the return value is `false` (it comes from `set` with a negative time). With an array of names it is `true`. Do not use the return value for checking the result._

## exists($name): bool
Return true if cookie with `$name` exists

## security_check($name): bool
Check if the security cookie exists and is valid

It returns `true` only when both cookies exist and the signature of the current value of the cookie matches the signature in the security cookie.

```php
if(Cookies::exists("permision") && Cookies::security_check("permision")) {
    // the value was not changed by the user
}
```

## get_security($name): string | bool
Return the value of the cookie, but only if the cookie exists and the security check is valid. Otherwise it returns `false`.

```php
$permision = Cookies::get_security("permision");
if($permision === false) {
    // cookie does not exist or was changed
}
```

## security_get($name): array | bool
Get the security information about the cookie, or `false` if the security cookie does not exist.

```php
[
    "hash"   => "5d41402abc4b2a76...", // HMAC signature
    "create" => "1735689600",          // Unix time of creating
    "url"    => "https://example.com"  // Router::url() at the time of creating
]
```

## security_delete()
Remove the security cookies that don't have parent cookies

It goes through all cookies named `SECURITY_<name>` and when the cookie `<name>` does not exist, the security cookie is deleted.

## create_ifnotExists($name, $value = "", $time = "+1 hour"): bool
Create cookie if the cookie does not exist

It always returns `true`. The `$time` is a string with the same format as in `set` (for example `"+1 day"`).

```php
Cookies::create_ifnotExists("visitor_id", bin2hex(random_bytes(8)), "+1 year");
```

## secret(): string
Return the server-side secret used for signing the cookies. The same secret is used by the CSRF tokens (see `Csrf`).

The secret is stored in the file `secret.json` next to the framework library file, in the key `cookies`. If the file or the key does not exist, it is created automatically with a random 256-bit value.

**Keep `secret.json` private** (do not commit it to the repository). When you change or delete it, all existing security cookies and CSRF tokens become invalid.

## expiresAt(int | string $time): int
Convert the `$time` (see the `$time` parameter of `set`) to an absolute Unix timestamp. `0` stays `0` (session cookie).

```php
Cookies::expiresAt("+1 day"); // time() + 86400
Cookies::expiresAt(3600);     // time() + 3600
```

## dump($onlyName = false)
Print an HTML table with all the current cookies. It is useful for debugging.

- The security cookies are highlighted in red
- When the parent cookie of a security cookie does not exist, the value is replaced with _DELETED SECURITY COOKIES_
- With `$onlyName = true` only the names (and the values under them) are printed in a one column table
- All the values are HTML escaped