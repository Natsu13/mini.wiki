# Mini PHP MVC Framework

[![PHP 8.3](https://img.shields.io/badge/PHP-8.3-blue.svg?logo=php)](https://www.php.net/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**A small, fast and simple PHP framework that stays out of your way.**

Mini is a very small and lightweight PHP Model-View-Controller (MVC) framework. It features attribute-based routing, user authentication, an ORM-like model layer with a query builder and HTTP request utilities. It is ideal for small projects and for learning how a framework works inside.

## Why Mini?

I built Mini on my own because I wanted a framework that is **light, simple and still fast**.

Most frameworks I tried came with a huge dependency tree, lots of magic and a long learning curve, even for a tiny project. I wanted the opposite: something I can read from top to bottom in an afternoon, fully understand, and bend to my needs. So I wrote it myself, and I use it in my own projects.

- **Lightweight:** no heavy dependencies, just PHP 8.3 and a handful of files.
- **Simple:** classic MVC structure, readable code, no hidden magic.
- **Fast:** a thin core with minimal overhead. Routes, compiled templates and the class map are cached.
- **Batteries included where it matters:** routing, models with a query builder, user management, CSRF protection, signed cookies, an HTTP client and config handling.
- **Modern PHP:** typed properties, attributes, annotations and reflection, so the framework does the boring parts for you.

If you want a full-stack giant, Mini is not for you. If you want something small that you can understand and extend, welcome!

## Table of Contents

- [Installation](#installation)
- [URL Rewriting & Security](#url-rewriting--security)
- [Getting Started](#getting-started)
- [Key Features](#key-features)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## Installation

### Prerequisites

- PHP 8.3 or higher
- Web server software (Apache or Nginx)
- MySQL or MariaDB database

### Setup Steps

1. **Clone the repository:**

```bash
   git clone https://github.com/Natsu13/mini.git
   cd mini
```

2. **Configure the database:**

   Create a database in your MySQL/MariaDB server (e.g. `mini`) and update the connection details in `index.php`:

```php
   // Params: host, db_name, user, password. Use strong credentials for production.
   $database->connect("127.0.0.1", "mini", "your_db_user", "your_db_password");
```

3. **Generate the tables from your models:**

   The framework can generate table schemas from your model definitions. For example, to get the SQL for the `User` model (as seen in `index.php` for the initial setup):

```php
   echo \Model::generateSyncQuery(User::class);
```

   Run the printed SQL in your database.

4. **Configure the web server:**

   Set the document root to the project's root directory (where `index.php` and `.htaccess` are located) and set up URL rewriting. **This step is important for security**, see [URL Rewriting & Security](#url-rewriting--security).

## URL Rewriting & Security

Mini uses a **single entry point**. Every request goes through `index.php`, where the router decides what to do. The web server configuration has to make sure that:

1. **Every request that is not an existing file or directory is rewritten to `index.php`** (the original path is passed in the `url` parameter), so the router can serve pretty URLs like `/login` or `/article/5`.
2. **Only `index.php` can be executed.** Other PHP files (`library.php`, controllers, models, views, compiled templates) must never be reachable from the browser.
3. **Internal directories are never served** (`temp`, `emails`, `errors`, `views`, `controllers`, `models`).
4. **Hidden files are never served** (`.git`, `.env`, `.htaccess`, ...), except `.well-known`.
5. **Generated and private files are never served.** Mini creates several files at runtime that must stay private:

| File / folder | What it is | Why it must be private |
|---|---|---|
| `secret.json` | Auto-generated random key used to sign cookies (HMAC), CSRF tokens and hashed IP addresses | Anyone who gets it can forge signed cookies and CSRF tokens |
| `routes.cache.json` | Route cache generated from your controllers (routes, controller names, file hashes). Used when `DEBUG` is not defined | Reveals your application structure |
| `autoload.cache.json` | Class map cache of the autoloader | Reveals file paths and class names |
| `errors/` | Error logs (`*.json`) with stack traces and file paths | Leaks internals and possibly sensitive data |
| `temp/` | Compiled view templates (executable PHP) | Must never be called directly |
| `.env`, `.env.dev` | Application configuration (can be encrypted) | Contains credentials |

> ⚠️ If you skip this step, anyone can download your secrets or logs just by guessing a file name. Always verify your setup (see below).

### Apache (`.htaccess`)

The repository ships with a ready-to-use `.htaccess`. Make sure `mod_rewrite` is enabled and that your virtual host allows overrides (`AllowOverride All`).

```apacheconf
RewriteEngine On
Options -Indexes

# Block hidden files and directories (.git, .env, .htaccess, ...) at any depth, except .well-known (Let's Encrypt etc.)
RewriteRule "(^|/)\.(?!well-known/)" - [R=404,L]

# Block internal directories
RewriteRule "^(temp|emails|errors|views|controllers|models)(/|$)" - [R=404,L]

# Block sensitive files by extension and by name
<FilesMatch "\.(json|env|log|ini)$|^(library\.php|README\.md)$">
    <IfModule mod_authz_core.c>
        Require all denied
    </IfModule>
    <IfModule !mod_authz_core.c>
        Order deny,allow
        Deny from all
    </IfModule>
</FilesMatch>

# Only index.php may be executed, comment this section out if you want to allow other PHP files to be executed
RewriteRule "^(?!index\.php$).+\.php$" - [R=404,L]

# Serve existing files and directories directly
RewriteCond %{REQUEST_FILENAME} -d [or]
RewriteCond %{REQUEST_FILENAME} -f
RewriteCond %{REQUEST_URI} !^/index\.php$
RewriteRule ^(.*)$ $1 [L,QSA]

# Everything else goes to the front controller
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule (.*) index.php?url=$1 [L]
```

What it does:

- **Hidden files** and directories return `404` at any depth.
- **Internal directories** return `404`.
- **Sensitive files** (`*.json`, `*.env`, `*.log`, `*.ini`, `library.php`, `README.md`) are denied. This covers `secret.json`, `routes.cache.json` and `autoload.cache.json`. It works on both Apache 2.4 and 2.2.
- **Other PHP files** return `404`, only `index.php` is executed.
- **Existing files** (such as your `assets/`) are served directly.
- **Everything else** is passed to `index.php` as `?url=<path>`.

> If you serve public `.json` files (for example a `manifest.json` in `assets/`), add an exception for them.
> If you need to execute other PHP files, comment out the "Only index.php may be executed" section.

### Nginx

Replace `yourdomain.com` and `/path/to/your/project` with your values and adjust the PHP-FPM socket to your PHP version. This configuration does the same as the `.htaccess` above.

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /path/to/your/project;
    index index.php;

    # Hidden files (except .well-known)
    location ~ /\.(?!well-known/) {
        return 404;
    }

    # Internal directories
    location ~ ^/(temp|emails|errors|views|controllers|models)(/|$) {
        return 404;
    }

    # Sensitive files
    location ~* \.(json|env|log|ini)$ {
        return 404;
    }
    location ~ ^/(library\.php|README\.md)$ {
        return 404;
    }

    # Only index.php may be executed by PHP-FPM
    location = /index.php {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
    location ~ \.php$ {
        return 404;
    }

    # Existing files are served directly, everything else goes to the router
    location / {
        try_files $uri $uri/ @htaccess_fallback;
    }

    location @htaccess_fallback {
        rewrite ^/(.*)$ /index.php?url=$1&$args last;
    }
}
```

Reload or restart Nginx to apply the changes.

### Verify your setup

After installation, all of these requests must return **403 or 404**:

```bash
curl -I https://yourdomain.com/secret.json
curl -I https://yourdomain.com/routes.cache.json
curl -I https://yourdomain.com/autoload.cache.json
curl -I https://yourdomain.com/errors/
curl -I https://yourdomain.com/.env
curl -I https://yourdomain.com/.git/config
curl -I https://yourdomain.com/library.php
```

Everything else (for example `/login`) must be handled by the router through `index.php`.

## Getting Started

### 1. Define a model

```php
#[\Table('users')]
class User extends \Model {
    #[\PrimaryKey]
    public ?int $id;

    #[\Column('login', length: 100)]
    public string $login;

    public string $password;

    public string $email;
}
```

The table is generated from the model, see [Installation](#setup-steps).

### 2. Create a controller with your first route

```php
namespace Controllers;

class HelloController extends \Controller {
    #[\Route('hello', \Method::GET, name: 'hello')]
    public function index() {
        return $this->json(["message" => "Hello from Mini!"]);
    }
}
```

Open `http://yourdomain.com/hello` and you should see the response.

### 3. Register and log in a user

```php
$userService->register("test", "password", "test@test.cz");
$userService->login("test", "password");

if ($userService->isAuthentificated()) {
    $user = $userService->current();
}
```

### 4. Query the database

```php
$users = db\User::where("login = 'test'")->limit(10);
```

## Key Features

### Routing

Routes are defined with the `#[Route]` attribute directly on controller methods. The router discovers the controllers in `controllers/` automatically and caches the result in `routes.cache.json`. The cache is rebuilt when a controller file changes, and it is not used when `DEBUG` is defined.

```php
namespace Controllers;

class ArticleController extends \Controller {
    #[\Route('article/<id>', \Method::GET, name: 'article.show')]
    public function index(\Models\Article $article) {
        $this->assertCanManage($article); // your own authorization check
        return $this->view("index", [
            "article" => $article,
            "author"  => $article->getAuthor(),
        ]);
    }
}
```

- `'article/<id>'` is the URL pattern, `<id>` is a route parameter.
- `\Method::GET` restricts the route to an HTTP method (`GET`, `POST`, `PUT`, `DELETE`, `HEAD`).
- `name: 'article.show'` gives the route a name, so you can redirect to it with `redirectToRoute()`.
- **Route Model Binding:** the `\Models\Article $article` parameter is resolved automatically from `<id>` using reflection. If the record does not exist, the request ends with a `404`.
- Controller actions return a response: `$this->view(...)`, `$this->json(...)`, `$this->redirect(...)` or `$this->redirectToRoute(...)`. Use `$this->abort(404)` to stop with an HTTP error.

You can also register simple routes directly in `index.php`:

```php
$router->add("login", "page=login");
$router->add("logout", function($args) use($userService, $router) {
    $userService->logout();
    $router->redirect("/");
});
```

### User Management

User registration, login and session management are built in.

```php
$userService->register("test", "password", "test@test.cz");
$userService->login("test", "password");
$userService->isAuthentificated();
$user = $userService->current();
```

### Database and Models

Define models with annotations and interact with the database using an ORM-like approach. Table schemas can be generated from the model definitions.

```php
$builder = db\User::where("login = 'admin'")
  ->where("id = :id", [":id" => 1])->limit(10);
```

### HTTP Requests

Make HTTP requests to external services:

```php
$http = new Http();
$response = $http->getJson(Router::url()."/apitest/")->getResponse();
```

### And more

- **Configuration** loaded from `.env` files, with support for encrypted `.env`
- **Signed cookies and CSRF protection** using a secret generated on the first run
- **Compiled and cached view templates** and a cached autoloader class map
- **Global error handler** that logs errors with stack traces and shows a detailed error page in debug mode

## Project Structure

The framework follows a standard MVC pattern. Key directories and files:

- `controllers/`: controller classes that handle requests, process input, interact with models and select views.
- `models/`: model classes that represent database tables and encapsulate business logic and data operations.
- `views/`: view files (PHP templates) responsible for presenting data to the user.
- `assets/`: public static files (CSS, JavaScript, images).
- `library.php`: the core library with the autoloader, router, models, services and helpers.
- `index.php`: the application entry point. It initializes the framework, sets up routing and dispatches requests to the controllers.
- `.htaccess`: Apache configuration for URL rewriting and protection of private files (see [URL Rewriting & Security](#url-rewriting--security)).
- `.env.example`: example configuration file.

## Contributing

Contributions are welcome! If you have suggestions or want to improve the framework, please:

1. Open an issue to discuss the change.
2. Fork the repository and submit a pull request with your improvements.

## License

This project is licensed under the MIT License.