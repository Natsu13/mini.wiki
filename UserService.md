# UserService

**If you don't want to use this feature you can define the constant `USE_USERS` as `false` before the library is loaded, then you can remove the models `User` and `Permission`.**

```php
define("USE_USERS", false);
require_once "library.php";
```

When it is turned off, the classes `UserService`, `LoginThrottle`, `UserServiceCheck` and `UserServiceLogin` do not exist and the attribute `#[Authorize]` cannot be used.

***

This framework provides you with a simple user service. It can login, register, get current user, check permissions, reset password, ...

You get it from the [container](Services), or you can inject it to the constructor of a [controller](Controller):

```php
$userService = Container::getInstance()->get(UserService::class);
```

| Method  | Description |
| ------------- | ------------- |
| check(string $login, string $email): UserServiceCheck  | Check if the user with login or email exists  |
| register(string $login, string $password, string $email, ?callable $callback = null): Models\User \| UserServiceCheck  | Register new user  |
| isAuthentificated(): bool | Return true if user is logged in |
| login(string $login, string $password, ?callable $callback = null): UserServiceLogin \| string | Login user with login (or email) and password |
| logout() | Logout current user |
| current(): ?Models\User | Return current logged in user |
| currentLevel(): int | Permission level of the current user (`0` for anonymous) |
| can(int $level): bool | `true` if the level of the current user is at least `$level` |
| refreshCurrent(): void | Forget the cached current user |
| isPasswordAcceptable(string $password): bool | `true` if the password is at least `MIN_PASSWORD_LENGTH` (8) characters long |
| hashPassword(string $password): string | Hash the password (`password_hash`) |
| verifyPassword(string $password, string $storedHash): bool | Verify the password with the hash |
| passwordNeedsRehash(string $storedHash): bool | `true` if the hash is old and should be created again |
| changePassword(string $password): bool | Change the password of the current user, `false` if nobody is logged in |
| resetPassword(string $email): UserServiceCheck | Send the email with the link for password reset |
| checkResetPasswordTicket(string $token, ?Models\User &$user, ?Models\Ticket &$ticket): UserServiceCheck | Check the token from the email |
| changePasswordByTicket(string $token, string $password): UserServiceCheck | Set the new password with the token from the email |
| getThrottle(): LoginThrottle | Protection against guessing the passwords |

## Required models

The service works with the models of your application (folder `/models/`). It expects these members:

| Model | Members | Used for |
| ------------- | ------------- | ------------- |
| `Models\User` | `id`, `login`, `password`, `email`, `permissionId`, `getPermission()`, static `find(string $login, string $email)`, static `findByEmail(string $email)` | Everything |
| `Models\Permission` | `level` (int) | `currentLevel()`, `can()`, `#[Authorize]` |
| `Models\Ticket`, `Models\TicketType`, `Models\TicketStatus` | `token`, `type`, `entityId`, `data`, `created`, `status`, `markUsed()`; `TicketType::PasswordReset`, `TicketStatus::New` | Password reset |
| `Models\LoginAttempt` | `login`, `ip`, `created` | Login throttle (optional) |

The `find` and `findByEmail` methods are not a part of the `Model` class, you must write them in your `User` model:

```php
public static function find(string $login, string $email): ?User {
    return self::where(fn(\QueryBuilderWhere $w) => $w->and(['login' => $login])->or(['email' => $email]))->fetch();
}

public static function findByEmail(string $email): ?User {
    return self::where(['email' => $email])->fetch();
}
```

_The method `register` sets `permissionId = 1` for every new user, so the permission with the id `1` must exist in your database._

## register

```php
$result = $userService->register("john", "secret123", "john@example.com");

if($result instanceof Models\User) {
    // the user was saved, you can use $result->id
} else {
    $message = match($result) {
        UserServiceCheck::LoginExists   => "This login is already used",
        UserServiceCheck::EmailExists   => "This email is already registered",
        UserServiceCheck::EmailInvalid  => "This email is not valid",
        UserServiceCheck::PasswordBad   => "The password must have at least 8 characters",
        default                         => "Registration failed",
    };
}
```

The optional `$callback` gets the new user before it is saved, so you can set your own values:

```php
$userService->register($login, $password, $email, function(Models\User $user) {
    $user->permissionId = 2;
});
```

The password is stored hashed with `password_hash`.

## login

The user can login with his login **or** email.

```php
$result = $userService->login($login, $password);

if($result === UserServiceLogin::Ok) {
    // the user is logged in
}
```

The optional `$callback` is called after the password is verified, but before the user is logged in. When it returns anything other than `true`, the login is canceled and the returned value is the result of `login`. It must be a `string` or a `UserServiceLogin` case.

```php
$result = $userService->login($login, $password, function(Models\User $user) {
    return $user->confirmed ? true : "not_confirmed";
});
```

After a successful login the user id is stored in the cookie (see [Cookies](Cookies)), so it cannot be changed in the browser.

## UserServiceCheck
The methods `check`, `register`, `resetPassword`, `checkResetPasswordTicket` and `changePasswordByTicket` can return this enum `UserServiceCheck`

| Enum  | Description |
| ------------- | ------------- |
| Ok | User doesn't exist in database (`check`), or the operation was successful |
| EmailExists | This email is already registered |
| EmailInvalid | This email address is not valid |
| LoginExists | This login is already registered |
| PasswordBad | Password is not usable (shorter than 8 characters) |
| WrongEmail | There is no user with this email (`resetPassword`) |
| WrongToken | The token for password reset is wrong, already used or expired |
| Unknown | A user was found, but neither the login nor the email is exactly the same |

## UserServiceLogin
The method `login` returns this enum `UserServiceLogin`

| Enum  | Description |
| ------------- | ------------- |
| Ok | User was logged in |
| WrongPassword | The password is wrong |
| WrongLogin | The login is wrong |
| Blocked | Too many failed attempts, try again later |

## Current user

```php
if($userService->isAuthentificated()) {
    $user = $userService->current(); // Models\User
}
```

The current user is loaded from the database **once per request**. After `login` and `logout` the cache is cleared automatically, use `refreshCurrent()` when you change the user in the database yourself.

## Permissions

The user has a permission (`Models\Permission`) with a number `level`.

```php
$userService->currentLevel(); // 0 for anonymous users
$userService->can(5);         // true if the level is 5 or more
```

For controllers you can use the attribute `#[Authorize(level: 5)]`, see [Controller](Controller).

## Login throttle

After **5** failed logins for the same login, or **20** for the same IP address, within 15 minutes, the method `login` returns `UserServiceLogin::Blocked`. The failed attempts are stored in the table of the model `Models\LoginAttempt`. When this model does not exist, the protection is turned off.

```php
$throttle = $userService->getThrottle();

$throttle->isBlocked($login, Utilities::ip()); // bool
$throttle->retryAfter($login, Utilities::ip()); // seconds to wait, 0 if not blocked
```

A successful login clears the failed attempts of the login.

## Passwords

- Passwords are hashed with `password_hash` (`PASSWORD_DEFAULT`).
- Old unsalted `sha1` hashes are still accepted, and they are replaced by a new hash automatically at the next successful login.
- The minimum length is `UserService::MIN_PASSWORD_LENGTH` (8).
- The column for the password must be long enough, 100 characters is OK.

```php
$userService->changePassword("new-password"); // for the logged in user
```

## Password reset

1. `resetPassword($email)` creates a ticket and sends an email with the link `{Router::url()}/password-reset-ticket/{token}/`. **You must create this route yourself.**
2. On that page call `checkResetPasswordTicket($token, $user, $ticket)` and show the form when it returns `UserServiceCheck::Ok`.
3. After the form is sent call `changePasswordByTicket($token, $password)`.

```php
$state = $userService->resetPassword($email);
// UserServiceCheck::Ok, EmailInvalid or WrongEmail

$state = $userService->changePasswordByTicket($token, $password);
// UserServiceCheck::Ok, WrongToken or PasswordBad
```

The token is valid for one hour and only once. The email is sent by `EmailService::send()`. When the constant `DEBUG` is defined, the email is not sent but saved to the folder `/emails` as an `.html` file.

## Example of a login controller

```php
<?php
namespace Controllers;

use AllowAnonymous;
use Method;
use Route;

#[AllowAnonymous]
class Login extends \Controller {
    private \UserService $userService;

    public function __construct(\UserService $userService) {
        $this->userService = $userService;
    }

    #[Route("login", Method::GET, name: "login")]
    public function index() {
        return $this->view("index");
    }

    #[Route("login", Method::POST, name: "login")]
    public function submit(string $login, string $password) {
        $result = $this->userService->login($login, $password);

        if($result === \UserServiceLogin::Ok) {
            return $this->redirect("/");
        }

        return $this->view("index", ["error" => $result]);
    }

    #[Route("logout")]
    public function logout() {
        $this->userService->logout();
        return $this->redirect("/");
    }
}
```

**The login page needs `#[AllowAnonymous]`**, otherwise the router would redirect anonymous users from the login page to the login page again when the authentication is required.

The form in `views/login/index.view`:

```html
<form method="post">
  {csrf}
  <input type="text" name="login" />
  <input type="password" name="password" />
  <button>Login</button>
</form>
```