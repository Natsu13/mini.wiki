# Layout

The `Layout` service renders `.view` template pages.

A `.view` file is a regular HTML file extended with control tags in curly brackets (`{if}`, `{for}`, `{$variable}`, ...). Before the page is rendered, it is compiled to plain PHP and stored in the `/temp/templates/` folder.

You can call it like this:

```php
$layout = Container::getInstance()->get(Layout::class);

$layout->render(ROOT . "/views/index.view", [
  "user" => $user
]);
```

It will load the view from `/views/index.view`.

If the file does not exist, an `Exception` with the message `Failed to load template "..."` is thrown.

## Method signature

```php
public function render(
    string $filename,
    mixed $model = null,
    bool $onlycompile = false,
    &$outputFile = null
): bool
```

| Parameter | Description |
|---|---|
| `$filename` | Absolute path to the `.view` file. |
| `$model` | Data available in the view as the `$model` variable (an array or an object). |
| `$onlycompile` | When `true`, the template is only compiled and not rendered. |
| `$outputFile` | Filled with the path of the compiled PHP file. |

The method returns `true` when the template was compiled during this call, and `false` when the cached compiled file was used.

## Using from a controller

Usually you do not call `Layout` directly. The router does it for you when a controller action returns a view:

```php
class HomeController extends Controller {
    #[Route("/")]
    public function index() {
        return $this->view("index", ["user" => $user]);
    }
}
```

The router looks for the view in this order:

1. `/views/{controller class in lowercase}/{view}.view` (the `Controllers\` namespace prefix is removed, `\` becomes `/`)
2. `/views/{view}.view`

If the view name is omitted (`$this->view($model)`), the name of the action method is used.

`$this->component("name", $model)` works the same way, but the output buffer is cleared before rendering and the script ends right after the view is sent. Use it for AJAX responses and other standalone fragments.

## Rendering

### Model

The model is **not** extracted into separate variables. Everything you pass to `render()` is available as `$model`:

```php
$layout->render(ROOT . "/views/profile.view", [
  "user" => $user,
  "title" => "My profile"
]);
```

```html
<h1>{$model["title"]}</h1>
<p>Hello {$model["user"]->name}</p>
```

When the model is an object, use `$model->property` instead.

### Output

| Syntax | Description |
|---|---|
| `{$expression}` | Prints the value **HTML-escaped**. |
| `{!$expression}` or `{raw $expression}` | Prints the value **without escaping**. Use it only for trusted HTML. |
| `{^$variable}` | Dumps the variable (debug output). |
| `{~/path}` | Prints the root URL of the application followed by the path. |
| `{route 'name'}` | Prints the URL of a named route. |
| `{route 'name', ['id' => $id]}` | Same, with route parameters. |
| `{csrf}` | Prints the hidden input with the anti-CSRF token. |
| `{flash}` | Prints pending flash messages (they are rendered only once). |

```html
<link rel="stylesheet" href="{~/css/app.css}" />

<p>{$model["user"]->name}</p>
<div>{!$model["articleHtml"]}</div>

<a href="{route 'user.detail', ['id' => $model['user']->id]}">Profile</a>

<form method="post">
  {csrf}
  <input type="text" name="name" />
</form>
```

How the escaping works:

- strings (and `Stringable` objects) are escaped with `htmlspecialchars`
- `null` is printed as an empty string
- `int`, `float` and `bool` values are passed through unchanged
- arrays and other objects throw an `InvalidArgumentException`; use `{^$var}` to dump them or `{for}` to iterate over them

### Conditions

```html
{if $model["user"] != null}
  <p>Welcome back!</p>
{elseif $model["guest"]}
  <p>Hello guest</p>
{else}
  <p>Please log in</p>
{/if}
```

### Loops

`{for}` supports both the classic `for` and the `foreach` syntax (when the expression contains ` as `). `{while}` works as in PHP.

```html
<ul>
  {for $model["items"] as $item}
    <li>{$item->name}</li>
  {/for}
</ul>

{for $i = 0; $i < 3; $i++}
  <span>{$i}</span>
{/for}

{var $n = 0}
{while $n < 3}
  <span>{$n}</span>
  {var $n++}
{/while}
```

Inside a loop you can use `{continueif condition}` and `{breakif condition}`:

```html
{for $model["items"] as $item}
  {continueif !$item->visible}
  {breakif $item->id > 100}
  <li>{$item->name}</li>
{/for}
```

### Variables

`{var}` runs a PHP statement (the `;` is added automatically if it is missing). `{use}` adds a `use` import.

```html
{use App\Services\Formatter}

{var $total = count($model["items"])}
<p>Total: {$total}</p>
```

### Conditional attributes

When an attribute contains only a single `{$expression}`, a `bool` value decides whether the attribute is written at all:

```html
<input type="checkbox" name="active" checked="{$model['user']->active}" />
```

- `true` - the attribute is printed (`checked="1"`)
- `false` - the attribute is omitted
- any other type - the attribute is always printed with the (escaped) value

You can also use control tags directly inside an element:

```html
<div class="item {if $active}active{/if}">...</div>
```

### Including other views

`{include}` renders another view with its own model. The name is relative to the `/views/` folder and the `.view` extension is added automatically.

```html
{include 'partials/header', ['title' => $model["title"]]}
```

This is the same as calling:

```php
$layout->render(ROOT . "/views/partials/header.view", ["title" => $title]);
```

The included view receives only the array you pass in, so read the values from `$model` there:

```html
<header>
  <h1>{$model["title"]}</h1>
</header>
```

### Capture

`{capture}` stores a rendered block instead of printing it.

```html
{capture 'menu'}
  <nav>...</nav>
{/capture}

<div class="sidebar">{!$menu}</div>
```

- With a quoted name (`{capture 'menu'}`) the output is saved to the variable `$menu`.
- With an unquoted name (`{capture menu}`) the output is saved to a PHP constant `menu` (it can be defined only once).

### Functions

You can declare a PHP function directly in the view. The body of `{function}` is treated as template markup, `{function!}` as pure PHP.

```html
{function renderBadge($text)}
  <span class="badge">{$text}</span>
{/function}

{renderBadge("New")}
```

### Comments

| Syntax | Description |
|---|---|
| `{% text %}` | Template comment, removed completely, never sent to the browser. |
| `{comment}...{/comment}` | Wraps the content in an HTML comment `<!-- ... -->`. |
| `<!-- text -->` | Regular HTML comments are kept in the output. |

### Curly brackets in CSS and JavaScript

A `{` followed by a space or a new line is not treated as a control tag, so inline styles and scripts work as you would expect:

```html
<style>
  body {
    margin: 0;
  }
</style>

<script>
  function hello() {
    console.log("hi");
  }
</script>
```

If you need a literal `{` or `}` right before text, escape it with a backslash: `\{` and `\}`.

### HTML elements

- `link`, `input`, `img`, `br` and `!doctype` do not need a closing tag; they are always written as `<input ... />`.
- All other elements must be closed in the right order. Same for control tags: every `{if}`, `{for}`, `{while}`, `{capture}` and `{function}` must be closed.

## Compiling and caching

The compiled file is stored as:

```
/temp/templates/{view name}.{hash}.template.php
```

The hash is built from the template engine version and the content of the `.view` file, so the template is recompiled automatically whenever you change it.

- If the compiled file already exists, it is included directly and the template is not parsed again.
- When the `DEBUG` constant is defined, the hash is always `debug` and the template is **recompiled on every request**.
- Compiled files older than one week are deleted. The cleanup runs at most once per hour.

Compile-time and render-time durations are measured with `DebugTimer` (`layout.render.parse.*` and `layout.render.include.*`).

### Compile only

If you just want to compile a template (for example during deployment) and not output it:

```php
$layout->render(ROOT . "/views/index.view", null, true, $compiledFile);
// $compiledFile now contains the path to /temp/templates/index.{hash}.template.php
```

## Errors

Syntax problems in a template throw `TemplaterV2Exception`. The message contains the file, the line and the column, and you can read them with `getRow()` and `getCol()`. Typical causes:

- an element closed by a different tag than the one that was opened
- a control tag that was not closed (`You don't close all your controll tokens!`)
- control tags closed in the wrong order