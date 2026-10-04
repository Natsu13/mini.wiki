# Http

This class is for easy creating http requests.

```php
$http = new Http();
$http->postJson(Router::url()."/apitest/")->getResponse();
```

This code will call `/apitest/` on your domain as POST json.

When you use `postJson` (or `getJson`) the `Accept` header is set to `application/json`, so `getResponse()` will return the decoded json as an **associative array**. The same happens when you set the `Accept` header to `application/json` yourself.

**This service needs the curl extension installed on your php server.**

## Basic usage

```php
$http = new Http();

// GET request, raw response (string)
$html = $http->get("https://example.com/page?id=5")->getResponse();

// POST json, decoded response (array)
$result = $http->postJson("https://example.com/api/user", ["name" => "John"])->getResponse();
```

The request is **lazy**. The methods `get`, `post`, `postJson`, ... only prepare the request, it is executed when you call `getResponse()` or `exec()`.

### Error handling

```php
$http = new Http();
$http->setExpectedStatus(201)->postJson("https://example.com/api/user", ["name" => "John"]);

$response = $http->getResponse();

if($http->isError()) {
    echo "Request failed: " . $http->getLastError() . " (errno " . $http->getErrno() . ")";
    echo "HTTP status: " . $http->getResponseStatusCode();
}
```

### Reusing the object

One `Http` object is meant for **one request**. After the request is executed, the `$executed` flag stays set and `getResponse()` will return the old response. When you want to send another request, create a new `Http` object or call `init()` first (it resets everything, including the headers).

```php
$http->init();
$http->get("https://example.com/other");
```

## Default values

| Setting | Default |
| ------------- | ------------- |
| `Accept` header | `*/*` |
| `Content-Type` header | `application/x-www-form-urlencoded` |
| Expected status | `200` |
| Total timeout | `30` seconds |
| Connect timeout | `10` seconds |
| TLS certificate verification | enabled |

## init(): void
Create a new curl handle and reset the whole state (response, headers, expected status, user and password, errors) to the default values.

It is called automatically in the constructor.

## insecure(bool $insecure = true): self
Disables the TLS certificate verification (`CURLOPT_SSL_VERIFYPEER` and `CURLOPT_SSL_VERIFYHOST`). It is useful for self-signed certificates in development.

**Do not use it in production**, an unverified HTTPS connection can be intercepted.

```php
$http->insecure()->get("https://localhost:8443/");
```

## setTimeout(int $seconds, ?int $connectSeconds = null): self
Set the total timeout of the request and the connect timeout (both in seconds).

If `$connectSeconds` is not set, it will be `min(10, $seconds)`.

```php
$http->setTimeout(5)->get("https://example.com/slow");
```

## setReturnTransfer($state = true): self
Set `returnTransfer = $state`

The value is applied when the request is prepared (`get`, `post`, ...):

`curl_setopt($this->curl, CURLOPT_RETURNTRANSFER, $this->returnTransfer);`

When it is `false` curl prints the response directly to the output instead of returning it.

## setAccept($accept = "application/json"): self
Set the `Accept` header to `$accept`

## setContentType($contentType = "application/x-www-form-urlencoded"): self
Set the `Content-Type` header to `$contentType`

## setExpectedStatus($expectedStatus = 200): self
Set the expected status to `$expectedStatus`, when the final status after the request is sent is not the expected one, `isError()` will return `true`.

The status is compared as an integer, so use `201` and not `"201"`.

## setAuthorization(string $token): self
Set the `Authorization` header to `$token`

## setAuthorizationBearer(string $token): self
This will just call the method `setAuthorization("Bearer ".$token)`

```php
$http->setAuthorizationBearer($token)->getJson("https://example.com/api/me");
```

## setUserPwd(string $user, string $pwd): self
Set the user and password for this request (basic authentication)

`curl_setopt($this->curl, CURLOPT_USERPWD, $user . ":" . $pwd);`

## addHeader(string $name, string $value): self
Set the header `$name` to `$value`

```php
$http->addHeader("X-Api-Key", "secret")->get("https://example.com/api");
```

## getHeaders(): array
Return all the headers you or the methods set, formatted as `"Name: value"` strings.

```php
[
  "Accept: */*",
  "Content-Type: application/x-www-form-urlencoded",
  "X-Api-Key: secret"
]
```

## exec(): self
With this method you can manually **exec** the **request**.

If both of **CURLOPT_IPRESOLVE** and **CURL_IPRESOLVE_V4** are defined, it will set `curl_setopt($this->curl, CURLOPT_IPRESOLVE, CURL_IPRESOLVE_V4);`

You can debug the request with these methods:

| Name  | Definition |
| ------------- | ------------- |
| getLastError(): string | Name of the last error. Only `CURLE_URL_MALFORMAT` (errno 3) and `CURLE_PEER_FAILED_VERIFICATION` (errno 60) are translated, otherwise it is `unknown` |
| getErrno(): int | `curl_errno` of the last request |
| getDebug(): ?array | `curl_getinfo` of the last request, `null` if not executed |
| isExecuted(): bool | If the request was executed |
| getUrl(): string | Last url for the request (after the query string was normalized) |
| isError(): bool | `false` if not **executed**. Otherwise `true` when there was a curl error (`errno != 0`), the request returned no response, or the response code is not `$expectedStatus` |
| getResponseStatusCode(): bool \| int | `false` if not **executed**, otherwise the HTTP status code |

_The original url (before the correction) is stored internally in `$originalUrl`, there is no getter for it._

## getResponse($forseJsonEncode = false): mixed
Execute the request if not already executed and then return the response.

If the `Accept` header is `application/json` (or `$forseJsonEncode` is `true`) it will transform the response to an array:

`return json_decode($this->response, true);`

When the response is not a valid json, you will get `null`.

```php
// the server does not send Accept: application/json, but we know it returns json
$data = $http->get("https://example.com/data.json")->getResponse(true);
```

## postJson(string $url, string | object | array $json = []): self
This method will send a **post** request to the `$url` and append the `$json` to the body. It sets the header `Content-Type` and also the header `Accept` to `application/json`.

The `$json` can be a ready json string or an array / object, which will be `json_encode`d for you.

`curl_setopt($this->curl, CURLOPT_POSTFIELDS, $json);`

```php
$http = new Http();
$data = $http->postJson("https://example.com/api/user", [
    "name" => "John",
    "age" => 30
])->getResponse();

// or with the json string
$data = (new Http())->postJson("https://example.com/api/user", '{"name": "John"}')->getResponse();
```

## postQuery(string $url, array $query, string $data = ""): self
This method will send a **post** request to the `$url` and append the `$query[]` to the `$url`, you can set additional `$data`

The `$data` will be `json_encode`d and sent as the body (`$json`).

`curl_setopt($this->curl, CURLOPT_POSTFIELDS, $json);`

_The `$query[]` is a key value pair, the values must be strings or numbers_

This method does **not** change the `Content-Type` header, so call `setContentType("application/json")` when the server needs it.

_The `$data` is a string and `json_encode` is called on it, so it is sent as a json string (the content is quoted and escaped). Use `postJson` when you want to send a json object._

Example:
```php
postQuery("http://localhost/postJson/", ["key" => "value"], "{'a': 1, 'b': 'hello'}");
```

This will call `http://localhost/postJson/?key=value`.

## post(string $url, array $data = []): self
This method will send a **post** request to the `$url`, you can set additional `$data`

The `$data` are sent as a form (`key=value&key2=value2`, every value is url encoded), so the values must be strings or numbers. The default `Content-Type` is `application/x-www-form-urlencoded`.

```php
$http = new Http();
$response = $http->post("https://example.com/login", [
    "user" => "john",
    "password" => "secret"
])->getResponse();
```

## getJson(string $url): self
This method will send a **get** request to the `$url` and set the headers `Content-Type` and `Accept` to `application/json`, so `getResponse()` returns an array.

```php
$user = (new Http())->getJson("https://example.com/api/user/5")->getResponse();
```

## get(string $url): self
This method will send a **get** request to the `$url`

## About the url

Before the request is sent, the url is normalized. Only the **scheme, host, port, path and query** are kept, and every query value is re-encoded with `rawurlencode`. The scheme defaults to `http` and the host to `localhost` when missing. A fragment (`#anchor`) and credentials in the url (`user:pass@host`) are dropped, use `setUserPwd()` for them.