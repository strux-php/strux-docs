---
title: API Response Helpers
slug: /api-responses
description: Complete reference for Strux API responses, HTTP status constants, controller methods, and global response helper functions.
---

# API Response Helpers

## Overview

Strux ships a complete set of API response helpers for every standard HTTP status code in
`Strux\Component\Http\Psr7\ResponseTrait::$statusTexts`.

There are three layers to understand:

| Layer | Location | Purpose |
| --- | --- | --- |
| Status constants | `Strux\Component\Http\Response` | Named integer values such as `Response::HTTP_NOT_FOUND` |
| Controller methods | `Strux\Component\Http\Controller\Api\Controller` | Convenience methods such as `$this->NotFound()` |
| Global helpers | `Strux\Support\Helpers\functions.php` | Functions such as `NotFound()` that can be called anywhere |

All controller methods and global helpers return an `ApiResponse` object.

:::info
`ApiResponse` extends `Strux\Component\Http\Response`, so every helper returns a normal Strux response that can be converted to PSR-7 and emitted like any other response.
:::

---

# The `ApiResponse` Envelope

Every API helper creates a JSON envelope:

```php
class ApiResponse extends Response
{
    public function __construct(
        int    $status = 200,
        mixed  $data = null,
        string $message = '',
        ?array $errors = null
    ) {
        parent::__construct('', $status);

        $payload = [
            'success' => $status >= 200 && $status < 300,
            'message' => $message,
        ];

        if ($data !== null) {
            $payload['data'] = $data;
        }

        if ($errors !== null) {
            $payload['errors'] = $errors;
        }

        $this->json($payload, $status);
    }
}
```

## Envelope fields

| Field | Always present? | Description |
| --- | --- | --- |
| `success` | Yes | `true` for `2xx` statuses; `false` for all other statuses |
| `message` | Yes | Human-readable summary message |
| `data` | Only when data is not `null` | The main payload |
| `errors` | Only when errors is not `null` | Validation or error details |

## Example: success response

```php
return Ok(
    ['id' => 1, 'title' => 'Starry Night'],
    'Artwork retrieved successfully.'
);
```

Response body:

```json
{
    "success": true,
    "message": "Artwork retrieved successfully.",
    "data": {
        "id": 1,
        "title": "Starry Night"
    }
}
```

## Example: validation failure

```php
return UnprocessableEntity([
    'email' => ['The email field is required.'],
]);
```

Response body:

```json
{
    "success": false,
    "message": "The given data was invalid.",
    "errors": {
        "email": ["The email field is required."]
    }
}
```

:::note
The `success` flag is derived only from the status code. A `3xx` helper will produce `"success": false` because it is not in the `2xx` range.
:::

---

# Three Ways to Return an API Response

## 1. Controller methods

Inside an API controller that extends `Strux\Component\Http\Controller\Api\Controller`:

```php
use Strux\Component\Http\ApiResponse;
use Strux\Component\Routing\Attributes\Route;

final class ArtworkController extends Controller
{
    #[Route('/artworks', methods: ['GET'])]
    public function index(): ApiResponse
    {
        return $this->Ok(Artwork::all());
    }
}
```

Controller methods are `protected`, so they are intended to be called from controllers.

## 2. Global helper functions

The same helpers are available globally:

```php
return Ok($artworks);

return NotFound('Artwork not found.');

return InternalServerError('Something went wrong.');
```

This works in controllers, services, middleware, closures, and anywhere else the Composer autoload files are loaded.

```php
final class ArtworkService
{
    public function find(int $id): ApiResponse
    {
        $artwork = Artwork::find($id);

        if ($artwork === null) {
            return NotFound('Artwork not found.');
        }

        return Ok($artwork);
    }
}
```

:::tip
Prefer the global helper when you want `return Ok(...)`. Use `$this->Ok(...)` when you are already inside an API controller and want to make the controller relationship explicit.
:::

## 3. Direct construction with constants

When you need full control, construct `ApiResponse` directly and use the status constants:

```php
use Strux\Component\Http\ApiResponse;
use Strux\Component\Http\Response;

return new ApiResponse(
    Response::HTTP_NOT_FOUND,
    null,
    'Artwork not found.',
    ['id' => 'No artwork matched the given id.']
);
```

Do this instead of hard-coding numeric status codes:

```php
// Less expressive
return new ApiResponse(404, null, 'Artwork not found.');

// Preferred
return new ApiResponse(Response::HTTP_NOT_FOUND, null, 'Artwork not found.');
```

---

# HTTP Status Constants

All standard status codes are defined as `public const HTTP_*` values on
`Strux\Component\Http\Response`.

```php
use Strux\Component\Http\Response;

$response->setStatusCode(Response::HTTP_ACCEPTED);

$response->json(
    ['status' => 'queued'],
    Response::HTTP_ACCEPTED
);
```

The constants are ordered exactly like `ResponseTrait::$statusTexts`: by ascending status code.

## Complete status, constant, method, and helper reference

| Code | Reason phrase | `Response` constant | Controller method | Global helper | Default message |
| ---: | --- | --- | --- | --- | --- |
| 100 | Continue | `Response::HTTP_CONTINUE` | `Continue()` | `ContinueResponse()` | `Continue` |
| 101 | Switching Protocols | `Response::HTTP_SWITCHING_PROTOCOLS` | `SwitchingProtocols()` | `SwitchingProtocols()` | `Switching Protocols` |
| 102 | Processing | `Response::HTTP_PROCESSING` | `Processing()` | `Processing()` | `Processing` |
| 200 | OK | `Response::HTTP_OK` | `Ok()` | `Ok()` | `Success` |
| 201 | Created | `Response::HTTP_CREATED` | `Created()` | `Created()` | `Resource created successfully` |
| 202 | Accepted | `Response::HTTP_ACCEPTED` | `Accepted()` | `Accepted()` | `Accepted` |
| 203 | Non-Authoritative Information | `Response::HTTP_NON_AUTHORITATIVE_INFORMATION` | `NonAuthoritativeInformation()` | `NonAuthoritativeInformation()` | `Non-Authoritative Information` |
| 204 | No Content | `Response::HTTP_NO_CONTENT` | `NoContent()` | `NoContent()` | `No content` |
| 205 | Reset Content | `Response::HTTP_RESET_CONTENT` | `ResetContent()` | `ResetContent()` | `Reset Content` |
| 206 | Partial Content | `Response::HTTP_PARTIAL_CONTENT` | `PartialContent()` | `PartialContent()` | `Partial Content` |
| 207 | Multi-Status | `Response::HTTP_MULTI_STATUS` | `MultiStatus()` | `MultiStatus()` | `Multi-Status` |
| 208 | Already Reported | `Response::HTTP_ALREADY_REPORTED` | `AlreadyReported()` | `AlreadyReported()` | `Already Reported` |
| 226 | IM Used | `Response::HTTP_IM_USED` | `IMUsed()` | `IMUsed()` | `IM Used` |
| 300 | Multiple Choices | `Response::HTTP_MULTIPLE_CHOICES` | `MultipleChoices()` | `MultipleChoices()` | `Multiple Choices` |
| 301 | Moved Permanently | `Response::HTTP_MOVED_PERMANENTLY` | `MovedPermanently()` | `MovedPermanently()` | `Moved Permanently` |
| 302 | Found | `Response::HTTP_FOUND` | `Found()` | `Found()` | `Found` |
| 303 | See Other | `Response::HTTP_SEE_OTHER` | `SeeOther()` | `SeeOther()` | `See Other` |
| 304 | Not Modified | `Response::HTTP_NOT_MODIFIED` | `NotModified()` | `NotModified()` | `Not Modified` |
| 305 | Use Proxy | `Response::HTTP_USE_PROXY` | `UseProxy()` | `UseProxy()` | `Use Proxy` |
| 307 | Temporary Redirect | `Response::HTTP_TEMPORARY_REDIRECT` | `TemporaryRedirect()` | `TemporaryRedirect()` | `Temporary Redirect` |
| 308 | Permanent Redirect | `Response::HTTP_PERMANENT_REDIRECT` | `PermanentRedirect()` | `PermanentRedirect()` | `Permanent Redirect` |
| 400 | Bad Request | `Response::HTTP_BAD_REQUEST` | `BadRequest()` | `BadRequest()` | `Bad Request` |
| 401 | Unauthorized | `Response::HTTP_UNAUTHORIZED` | `Unauthorized()` | `Unauthorized()` | `Unauthorized` |
| 402 | Payment Required | `Response::HTTP_PAYMENT_REQUIRED` | `PaymentRequired()` | `PaymentRequired()` | `Payment Required` |
| 403 | Forbidden | `Response::HTTP_FORBIDDEN` | `Forbidden()` | `Forbidden()` | `Forbidden` |
| 404 | Not Found | `Response::HTTP_NOT_FOUND` | `NotFound()` | `NotFound()` | `Resource not found` |
| 405 | Method Not Allowed | `Response::HTTP_METHOD_NOT_ALLOWED` | `MethodNotAllowed()` | `MethodNotAllowed()` | `Method Not Allowed` |
| 406 | Not Acceptable | `Response::HTTP_NOT_ACCEPTABLE` | `NotAcceptable()` | `NotAcceptable()` | `Not Acceptable` |
| 407 | Proxy Authentication Required | `Response::HTTP_PROXY_AUTHENTICATION_REQUIRED` | `ProxyAuthenticationRequired()` | `ProxyAuthenticationRequired()` | `Proxy Authentication Required` |
| 408 | Request Timeout | `Response::HTTP_REQUEST_TIMEOUT` | `RequestTimeout()` | `RequestTimeout()` | `Request Timeout` |
| 409 | Conflict | `Response::HTTP_CONFLICT` | `Conflict()` | `Conflict()` | `Conflict` |
| 410 | Gone | `Response::HTTP_GONE` | `Gone()` | `Gone()` | `Gone` |
| 411 | Length Required | `Response::HTTP_LENGTH_REQUIRED` | `LengthRequired()` | `LengthRequired()` | `Length Required` |
| 412 | Precondition Failed | `Response::HTTP_PRECONDITION_FAILED` | `PreconditionFailed()` | `PreconditionFailed()` | `Precondition Failed` |
| 413 | Payload Too Large | `Response::HTTP_PAYLOAD_TOO_LARGE` | `PayloadTooLarge()` | `PayloadTooLarge()` | `Payload Too Large` |
| 414 | URI Too Long | `Response::HTTP_URI_TOO_LONG` | `URITooLong()` | `URITooLong()` | `URI Too Long` |
| 415 | Unsupported Media Type | `Response::HTTP_UNSUPPORTED_MEDIA_TYPE` | `UnsupportedMediaType()` | `UnsupportedMediaType()` | `Unsupported Media Type` |
| 416 | Range Not Satisfiable | `Response::HTTP_RANGE_NOT_SATISFIABLE` | `RangeNotSatisfiable()` | `RangeNotSatisfiable()` | `Range Not Satisfiable` |
| 417 | Expectation Failed | `Response::HTTP_EXPECTATION_FAILED` | `ExpectationFailed()` | `ExpectationFailed()` | `Expectation Failed` |
| 418 | I'm a teapot | `Response::HTTP_I_AM_A_TEAPOT` | `ImATeapot()` | `ImATeapot()` | `I'm a teapot` |
| 421 | Misdirected Request | `Response::HTTP_MISDIRECTED_REQUEST` | `MisdirectedRequest()` | `MisdirectedRequest()` | `Misdirected Request` |
| 422 | Unprocessable Entity | `Response::HTTP_UNPROCESSABLE_ENTITY` | `UnprocessableEntity()` | `UnprocessableEntity()` | `The given data was invalid.` |
| 423 | Locked | `Response::HTTP_LOCKED` | `Locked()` | `Locked()` | `Locked` |
| 424 | Failed Dependency | `Response::HTTP_FAILED_DEPENDENCY` | `FailedDependency()` | `FailedDependency()` | `Failed Dependency` |
| 425 | Too Early | `Response::HTTP_TOO_EARLY` | `TooEarly()` | `TooEarly()` | `Too Early` |
| 426 | Upgrade Required | `Response::HTTP_UPGRADE_REQUIRED` | `UpgradeRequired()` | `UpgradeRequired()` | `Upgrade Required` |
| 428 | Precondition Required | `Response::HTTP_PRECONDITION_REQUIRED` | `PreconditionRequired()` | `PreconditionRequired()` | `Precondition Required` |
| 429 | Too Many Requests | `Response::HTTP_TOO_MANY_REQUESTS` | `TooManyRequests()` | `TooManyRequests()` | `Too Many Requests` |
| 431 | Request Header Fields Too Large | `Response::HTTP_REQUEST_HEADER_FIELDS_TOO_LARGE` | `RequestHeaderFieldsTooLarge()` | `RequestHeaderFieldsTooLarge()` | `Request Header Fields Too Large` |
| 451 | Unavailable For Legal Reasons | `Response::HTTP_UNAVAILABLE_FOR_LEGAL_REASONS` | `UnavailableForLegalReasons()` | `UnavailableForLegalReasons()` | `Unavailable For Legal Reasons` |
| 500 | Internal Server Error | `Response::HTTP_INTERNAL_SERVER_ERROR` | `InternalServerError()` | `InternalServerError()` | `Internal server error.` |
| 501 | Not Implemented | `Response::HTTP_NOT_IMPLEMENTED` | `NotImplemented()` | `NotImplemented()` | `Not Implemented` |
| 502 | Bad Gateway | `Response::HTTP_BAD_GATEWAY` | `BadGateway()` | `BadGateway()` | `Bad Gateway` |
| 503 | Service Unavailable | `Response::HTTP_SERVICE_UNAVAILABLE` | `ServiceUnavailable()` | `ServiceUnavailable()` | `Service Unavailable` |
| 504 | Gateway Timeout | `Response::HTTP_GATEWAY_TIMEOUT` | `GatewayTimeout()` | `GatewayTimeout()` | `Gateway Timeout` |
| 505 | HTTP Version Not Supported | `Response::HTTP_VERSION_NOT_SUPPORTED` | `HTTPVersionNotSupported()` | `HTTPVersionNotSupported()` | `HTTP Version Not Supported` |
| 506 | Variant Also Negotiates | `Response::HTTP_VARIANT_ALSO_NEGOTIATES` | `VariantAlsoNegotiates()` | `VariantAlsoNegotiates()` | `Variant Also Negotiates` |
| 507 | Insufficient Storage | `Response::HTTP_INSUFFICIENT_STORAGE` | `InsufficientStorage()` | `InsufficientStorage()` | `Insufficient Storage` |
| 508 | Loop Detected | `Response::HTTP_LOOP_DETECTED` | `LoopDetected()` | `LoopDetected()` | `Loop Detected` |
| 510 | Not Extended | `Response::HTTP_NOT_EXTENDED` | `NotExtended()` | `NotExtended()` | `Not Extended` |
| 511 | Network Authentication Required | `Response::HTTP_NETWORK_AUTHENTICATION_REQUIRED` | `NetworkAuthenticationRequired()` | `NetworkAuthenticationRequired()` | `Network Authentication Required` |

---

# Signature Patterns

Most helpers follow one of four patterns. This keeps the API predictable while still preserving a few familiar special cases.

## Data response pattern

Used by informational, success, and redirection statuses.

```php
function ExampleName(
    mixed $data = null,
    string $message = 'Reason Phrase'
): ApiResponse;
```

Examples:

```php
return Accepted($job, 'Job queued.');
return TemporaryRedirect(null, 'Please use the new endpoint.');
return PartialContent($page);
```

Methods using this pattern:

```text
Continue
SwitchingProtocols
Processing
Ok
Created
Accepted
NonAuthoritativeInformation
ResetContent
PartialContent
MultiStatus
AlreadyReported
IMUsed
MultipleChoices
MovedPermanently
Found
SeeOther
NotModified
UseProxy
TemporaryRedirect
PermanentRedirect
```

:::note
`Ok()` keeps its original default message, `Success`. `Created()` keeps its original default message, `Resource created successfully`.
:::

## No-content pattern

```php
function NoContent(): ApiResponse;
```

```php
return NoContent();
```

This returns status `204` with no data and the message `No content`.

## Error response pattern

Used by all client-error and server-error statuses except `422`.

```php
function ExampleName(
    string $message = 'Reason Phrase',
    ?array $errors = null
): ApiResponse;
```

Examples:

```php
return BadRequest('Invalid input', [
    'email' => ['The email field is required.'],
]);

return Conflict('This email is already in use.');

return TooManyRequests('Please retry after 60 seconds.', [
    'retry_after' => 60,
]);
```

Methods using this pattern:

```text
BadRequest
Unauthorized
PaymentRequired
Forbidden
NotFound
MethodNotAllowed
NotAcceptable
ProxyAuthenticationRequired
RequestTimeout
Conflict
Gone
LengthRequired
PreconditionFailed
PayloadTooLarge
URITooLong
UnsupportedMediaType
RangeNotSatisfiable
ExpectationFailed
ImATeapot
MisdirectedRequest
Locked
FailedDependency
TooEarly
UpgradeRequired
PreconditionRequired
TooManyRequests
RequestHeaderFieldsTooLarge
UnavailableForLegalReasons
InternalServerError
NotImplemented
BadGateway
ServiceUnavailable
GatewayTimeout
HTTPVersionNotSupported
VariantAlsoNegotiates
InsufficientStorage
LoopDetected
NotExtended
NetworkAuthenticationRequired
```

## Validation pattern

```php
function UnprocessableEntity(
    array $errors,
    string $message = 'The given data was invalid.'
): ApiResponse;
```

```php
return UnprocessableEntity([
    'name' => ['The name field is required.'],
]);
```

This signature intentionally keeps validation errors as the first argument.

---

# Special Naming Rules

## `InternalServerError()`

The `500 Internal Server Error` helper is named `InternalServerError()`.

```php
return InternalServerError();

return InternalServerError('Database unavailable.', [
    'db' => 'Connection timed out.',
]);
```

:::warning
The old `InternalServer()` name was removed. There is no compatibility alias. Replace any `InternalServer(...)` call with `InternalServerError(...)`.
:::

## `ContinueResponse()`

The controller method for `100 Continue` is still:

```php
$this->Continue()
```

PHP methods may use reserved words such as `continue`, but global functions cannot. Therefore the global helper is:

```php
return ContinueResponse();
```

There is no global `Continue()` function.

## Acronym capitalization

Reason phrases containing acronyms keep their acronym casing:

| Status | Method | Constant |
| --- | --- | --- |
| 226 IM Used | `IMUsed()` | `HTTP_IM_USED` |
| 414 URI Too Long | `URITooLong()` | `HTTP_URI_TOO_LONG` |
| 505 HTTP Version Not Supported | `HTTPVersionNotSupported()` | `HTTP_VERSION_NOT_SUPPORTED` |

---

# Practical Examples

## A health endpoint

A common use for `Ok()` is a lightweight health check:

```php
use Strux\Component\Http\ApiResponse;
use Strux\Component\Routing\Attributes\Route;

final class HealthController extends Controller
{
    #[Route('/health', methods: ['GET'], name: 'health')]
    public function index(): ApiResponse
    {
        return Ok(['status' => 'ok']);
    }
}
```

Response:

```json
{
    "success": true,
    "message": "Success",
    "data": {
        "status": "ok"
    }
}
```

## Create resource

```php
return Created($artwork, 'Artwork created successfully.');
```

## Accepted background job

```php
return Accepted(
    ['job_id' => $job->id],
    'The job has been queued.'
);
```

## No content after delete

```php
return NoContent();
```

## Bad request with details

```php
return BadRequest('Invalid request payload.', [
    'title' => ['The title field is required.'],
]);
```

## Authentication and authorization

```php
return Unauthorized('Authentication required.');

return Forbidden('You do not have permission to perform this action.');
```

## Missing resource

```php
return NotFound('Artwork not found.');
```

## Rate limiting

```php
return TooManyRequests('Too many attempts. Try again later.', [
    'retry_after' => 60,
]);
```

## Server failure

```php
return InternalServerError('Unable to process the request.');
```

## Direct construction with a constant

```php
use Strux\Component\Http\ApiResponse;
use Strux\Component\Http\Response;

return new ApiResponse(
    Response::HTTP_SERVICE_UNAVAILABLE,
    null,
    'The service is temporarily unavailable.',
    ['retry_after' => 120]
);
```

---

# Global Helper Availability

The helpers are defined in:

```text
strux-framework/src/Support/Helpers/functions.php
```

That file is registered in the framework Composer autoload:

```json
{
    "autoload": {
        "files": [
            "src/Support/Helpers/functions.php",
            "src/Support/Helpers/custom.php"
        ]
    }
}
```

## `function_exists()` guards

Every helper is wrapped in a `function_exists()` check:

```php
if (!function_exists('Ok')) {
    function Ok(mixed $data = null, string $message = 'Success'): ApiResponse
    {
        return new ApiResponse(Response::HTTP_OK, $data, $message);
    }
}
```

This prevents fatal errors from duplicate function declarations.

:::caution
Because the guard means "first definition wins", if your application defines its own global `Ok()`, `NotFound()`, etc. before Composer loads the framework helpers, your function will be used instead. Avoid defining global functions with the same names unless you intentionally want to override them.
:::

## If a helper is not found

Run:

```bash
composer dump-autoload
```

Then make sure your entry point requires Composer's autoloader:

```php
require __DIR__ . '/../vendor/autoload.php';
```

---

# Status Codes and Reason Phrases

Strux keeps a single map of standard reason phrases in:

```text
strux-framework/src/Component/Http/Psr7/ResponseTrait.php
```

That map is used by PSR-7 responses to fill in the reason phrase when a custom one is not supplied:

```php
$response = $response->withStatus(Response::HTTP_NOT_FOUND);

echo $response->getStatusCode();    // 404
echo $response->getReasonPhrase();  // Not Found
```

When emitting a response, `ResponseEmitter` writes the status line using both values:

```text
HTTP/1.1 404 Not Found
```

:::note
`ApiResponse` sets the status code but does not override the reason phrase. The standard phrase comes from `ResponseTrait::$statusTexts`.
:::

---

# Empty Response Bodies

The PSR-7 emitter suppresses the body for statuses where a body is not expected:

```text
204 No Content
205 Reset Content
304 Not Modified
```

This means helpers such as `NoContent()` still produce a normalized `ApiResponse`, but the emitted PSR-7 response will not stream the JSON body for those statuses.

---

# Migration Notes

## Rename `InternalServer()` to `InternalServerError()`

```php
// Old
return $this->InternalServer('Something went wrong.');

// New
return $this->InternalServerError('Something went wrong.');
```

Or globally:

```php
// Old
return InternalServer('Something went wrong.');

// New
return InternalServerError('Something went wrong.');
```

## Use `ContinueResponse()` globally

```php
// Controller
return $this->Continue();

// Anywhere else
return ContinueResponse();
```

## Prefer constants over integers

```php
// Avoid
return new ApiResponse(429, null, 'Slow down.');

// Preferred
return new ApiResponse(Response::HTTP_TOO_MANY_REQUESTS, null, 'Slow down.');
```

---

# Choosing the Right Helper

| Situation | Recommended helper |
| --- | --- |
| Normal successful response | `Ok()` |
| Resource created | `Created()` |
| Job accepted for later processing | `Accepted()` |
| Successful response with no body | `NoContent()` |
| Partial result set | `PartialContent()` |
| Generic client-side bad input | `BadRequest()` |
| Login required | `Unauthorized()` |
| Authenticated but not allowed | `Forbidden()` |
| Resource does not exist | `NotFound()` |
| Method not supported | `MethodNotAllowed()` |
| Validation failed | `UnprocessableEntity()` |
| Duplicate resource | `Conflict()` |
| Too many requests | `TooManyRequests()` |
| Unexpected server failure | `InternalServerError()` |
| Dependency temporarily down | `ServiceUnavailable()` |
| 100 Continue informational response | `ContinueResponse()` globally / `Continue()` in controllers |

---

# Best Practices

1. **Use semantic helpers.** Prefer `Conflict()` over `BadRequest()` when the real problem is a duplicate resource.
2. **Keep messages human-readable.** Messages are for API consumers, logs, and debugging.
3. **Use `errors` for structured details.** Do not embed error structures inside `message`.
4. **Do not return `2xx` for failures.** The `success` flag is derived from the status code.
5. **Use constants when constructing directly.** This avoids magic numbers.
6. **Use `UnprocessableEntity()` for validation.** It keeps the validation errors argument first.
7. **Use `NoContent()` for empty successful operations.** Especially deletes.
8. **Do not redefine global helpers.** Their `function_exists()` guards mean the first definition wins.
9. **Avoid `InternalServer()`.** It no longer exists; use `InternalServerError()`.
10. **Use `ContinueResponse()` outside controllers.** PHP does not allow a global function named `Continue()`.

---

# Related Documentation

- [Response](./response.md) — the general `Response` builder, headers, caching, redirects, and PSR-7 conversion
- [Controllers](./controllers.md) — controller conventions and response helpers
- [Request & Response](./request-and-response.md) — how requests and responses fit together
- [Error Handling](./error-handling.md) — exceptions and error responses

---

# Summary

Strux provides:

- 61 standard `Response::HTTP_*` constants
- 61 API controller response methods
- 61 global helper functions
- A consistent JSON envelope via `ApiResponse`
- Predictable signatures grouped by response category
- Direct support for every standard reason phrase in `ResponseTrait`

Use `$this->Ok(...)` in API controllers, `Ok(...)` anywhere else, and `Response::HTTP_*` constants whenever you need to construct responses manually.
