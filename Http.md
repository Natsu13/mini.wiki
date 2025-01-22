This class is for easy creating http requests

```php
$http = new Http();
$http->postJson(Router::url()."/apitest/")->getResponse()
```

This code will call /apitest/ on your domain as POST json

When you postJson you will get back json object or when the request header `Accept` is set to `application/json`

**This service need you to have installed curl on php server**

## setReturnTransfer($state = true): self
Set `returnTransfer = $state`

`curl_setopt($this->curl, CURLOPT_RETURNTRANSFER, $this->returnTransfer);`

## setAccept($accept = "application/json"): self
Set the `Accept` header to `$accept`

## setContentType($contentType = "application/x-www-form-urlencoded"): self
Set the `Content-Type` header to `$contentType`

## setExpectedStatus($expectedStatus = 200): self
Set the expected status to `$expectedStatus`, when the final status after the request is sended is not the expected the method will set error state to `true`

## setAuthorization(string $token): self
Set the `Authorization` header to `$token`

## setAuthorizationBearer(string $token): self
This will just call the method `setAuthorization("Bearer ".$token)`

## setUserPwd(string $user, string $pwd): self
Set the user and password for this request

`curl_setopt($this->curl, CURLOPT_USERPWD, $user . ":" . $pwd);`

## addHeader(string $name, string $value): self
Set the header `$name` to `$value`

## getHeaders(): array
Return all the header you or methods set

## exec(): self
With this method you can manualy **exec** the **request**

If is defined booth of this **CURLOPT_IPRESOLVE** and **CURL_IPRESOLVE_V4**

It will set `curl_setopt($this->curl, CURLOPT_IPRESOLVE, CURL_IPRESOLVE_V4);`

You can debug the reqest with this methods:

| Name  | Definition |
| ------------- | ------------- |
| getLastError(): string | if last lastErrno is known it will set the error name like CURLE_URL_MALFORMAT, CURLE_PEER_FAILED_VERIFICATION, ... |
| getErrno(): int | curl_errno |
| getDebug(): string | curl_getinfo |
| isExecuted(): bool | if the request was executed |
| getUrl(): string | last url for the request |
| isError(): bool | this method return false if not **executed** or there is no `$response` or `$code` or response code is not `$expectedStatus`|
| getResponseStatusCode(): bool \| int | `false` if not **executed** |
| private $originalUrl | url before correction |

## getResponse($forseJsonEncode = false): mixed 
Execute the request if not and then return the response

If the `Accept` header is `application/json` it will transform the response to object

`return json_decode($this->response, true);`

## postJson(string $url, string $json = null): self
This method will send **post** request to the `$url` and append the `$json` to body and set header `Content-Type` to `application/json`

`curl_setopt($this->curl, CURLOPT_POSTFIELDS, $json);`

## postQuery(string $url, array $query, string $data = ""): self
This method will send **post** request to the `$url` and append the `$query[]` to the `$url`, you can set aditional `$data`

The `$data` will be json_encoded and send as `$json`

`curl_setopt($this->curl, CURLOPT_POSTFIELDS, $json);`

_The `$query[]` is key value pair_

Example: 
```php
postQuery("http://localhost/postJson/", ["key" => "value"], "{'a': 1, 'b': 'hello'}");
```

## post(string $url, array $data = []): self
This method will send **post** request to the `$url`, you can set aditional `$data`

## getJson(string $url): self
This method will send **get** request to the `$url` and set header `Content-Type` to `application/json`

## get(string $url): self
This method will send **get** request to the `$url`