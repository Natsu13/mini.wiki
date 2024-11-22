This service can render `.view` template pages

This page is then transform to php in `/temp/templates/` folder

You can call it like this 

```php
$layout->render(ROOT."/views/index.view", [
  "user" => $user
]);
```

It will load the view from `/views/index.view`

## Rendering

_TODO_