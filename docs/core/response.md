---
title: Response
slug: /response
description: Building HTTP responses in Strux.
---

# Response

## Overview

The `Response` object represents the outgoing HTTP response sent back to the client.

It provides a fluent and expressive API for:

- Setting status codes
- Managing headers
- Returning JSON
- Performing redirects
- Controlling caching behavior
- Returning standardized JSON API envelopes through `ApiResponse`
- Converting to PSR-7 responses

Strux responses are framework-level abstractions that are later converted into **PSR-7 compliant responses** before being emitted to the browser.

:::info
Controllers should always return a `Response` instance (or data that Strux can convert into one).
:::

---

# Creating a Response

## Basic Response

```php
return new Response('Hello World');
```

By default:

* Status code: `200`
* Headers: empty
* Content-Type: inferred or set later

---

## Setting Status Code

```php
return (new Response('Created'))
    ->setStatusCode(201);
```

Use the named constants from `Strux\Component\Http\Response` instead of magic numbers:

```php
use Strux\Component\Http\Response;

return (new Response('Created'))
    ->setStatusCode(Response::HTTP_CREATED);
```

### Valid status code ranges

- `Strux\Component\Http\Response::setStatusCode()` accepts codes from `100` through `598`.
- `Strux\Component\Http\Psr7\ResponseTrait::withStatus()` accepts codes from `100` through `599`.
- The standard registered HTTP codes used by Strux are `100` through `511`.

:::tip
Prefer `Response::HTTP_*` constants. They are self-documenting, prevent typos, and work with both the framework response builder and `ApiResponse`.
:::

### Complete HTTP status constants

| Code | Reason phrase | Constant |
| ---: | --- | --- |
| 100 | Continue | `Response::HTTP_CONTINUE` |
| 101 | Switching Protocols | `Response::HTTP_SWITCHING_PROTOCOLS` |
| 102 | Processing | `Response::HTTP_PROCESSING` |
| 200 | OK | `Response::HTTP_OK` |
| 201 | Created | `Response::HTTP_CREATED` |
| 202 | Accepted | `Response::HTTP_ACCEPTED` |
| 203 | Non-Authoritative Information | `Response::HTTP_NON_AUTHORITATIVE_INFORMATION` |
| 204 | No Content | `Response::HTTP_NO_CONTENT` |
| 205 | Reset Content | `Response::HTTP_RESET_CONTENT` |
| 206 | Partial Content | `Response::HTTP_PARTIAL_CONTENT` |
| 207 | Multi-Status | `Response::HTTP_MULTI_STATUS` |
| 208 | Already Reported | `Response::HTTP_ALREADY_REPORTED` |
| 226 | IM Used | `Response::HTTP_IM_USED` |
| 300 | Multiple Choices | `Response::HTTP_MULTIPLE_CHOICES` |
| 301 | Moved Permanently | `Response::HTTP_MOVED_PERMANENTLY` |
| 302 | Found | `Response::HTTP_FOUND` |
| 303 | See Other | `Response::HTTP_SEE_OTHER` |
| 304 | Not Modified | `Response::HTTP_NOT_MODIFIED` |
| 305 | Use Proxy | `Response::HTTP_USE_PROXY` |
| 307 | Temporary Redirect | `Response::HTTP_TEMPORARY_REDIRECT` |
| 308 | Permanent Redirect | `Response::HTTP_PERMANENT_REDIRECT` |
| 400 | Bad Request | `Response::HTTP_BAD_REQUEST` |
| 401 | Unauthorized | `Response::HTTP_UNAUTHORIZED` |
| 402 | Payment Required | `Response::HTTP_PAYMENT_REQUIRED` |
| 403 | Forbidden | `Response::HTTP_FORBIDDEN` |
| 404 | Not Found | `Response::HTTP_NOT_FOUND` |
| 405 | Method Not Allowed | `Response::HTTP_METHOD_NOT_ALLOWED` |
| 406 | Not Acceptable | `Response::HTTP_NOT_ACCEPTABLE` |
| 407 | Proxy Authentication Required | `Response::HTTP_PROXY_AUTHENTICATION_REQUIRED` |
| 408 | Request Timeout | `Response::HTTP_REQUEST_TIMEOUT` |
| 409 | Conflict | `Response::HTTP_CONFLICT` |
| 410 | Gone | `Response::HTTP_GONE` |
| 411 | Length Required | `Response::HTTP_LENGTH_REQUIRED` |
| 412 | Precondition Failed | `Response::HTTP_PRECONDITION_FAILED` |
| 413 | Payload Too Large | `Response::HTTP_PAYLOAD_TOO_LARGE` |
| 414 | URI Too Long | `Response::HTTP_URI_TOO_LONG` |
| 415 | Unsupported Media Type | `Response::HTTP_UNSUPPORTED_MEDIA_TYPE` |
| 416 | Range Not Satisfiable | `Response::HTTP_RANGE_NOT_SATISFIABLE` |
| 417 | Expectation Failed | `Response::HTTP_EXPECTATION_FAILED` |
| 418 | I'm a teapot | `Response::HTTP_I_AM_A_TEAPOT` |
| 421 | Misdirected Request | `Response::HTTP_MISDIRECTED_REQUEST` |
| 422 | Unprocessable Entity | `Response::HTTP_UNPROCESSABLE_ENTITY` |
| 423 | Locked | `Response::HTTP_LOCKED` |
| 424 | Failed Dependency | `Response::HTTP_FAILED_DEPENDENCY` |
| 425 | Too Early | `Response::HTTP_TOO_EARLY` |
| 426 | Upgrade Required | `Response::HTTP_UPGRADE_REQUIRED` |
| 428 | Precondition Required | `Response::HTTP_PRECONDITION_REQUIRED` |
| 429 | Too Many Requests | `Response::HTTP_TOO_MANY_REQUESTS` |
| 431 | Request Header Fields Too Large | `Response::HTTP_REQUEST_HEADER_FIELDS_TOO_LARGE` |
| 451 | Unavailable For Legal Reasons | `Response::HTTP_UNAVAILABLE_FOR_LEGAL_REASONS` |
| 500 | Internal Server Error | `Response::HTTP_INTERNAL_SERVER_ERROR` |
| 501 | Not Implemented | `Response::HTTP_NOT_IMPLEMENTED` |
| 502 | Bad Gateway | `Response::HTTP_BAD_GATEWAY` |
| 503 | Service Unavailable | `Response::HTTP_SERVICE_UNAVAILABLE` |
| 504 | Gateway Timeout | `Response::HTTP_GATEWAY_TIMEOUT` |
| 505 | HTTP Version Not Supported | `Response::HTTP_VERSION_NOT_SUPPORTED` |
| 506 | Variant Also Negotiates | `Response::HTTP_VARIANT_ALSO_NEGOTIATES` |
| 507 | Insufficient Storage | `Response::HTTP_INSUFFICIENT_STORAGE` |
| 508 | Loop Detected | `Response::HTTP_LOOP_DETECTED` |
| 510 | Not Extended | `Response::HTTP_NOT_EXTENDED` |
| 511 | Network Authentication Required | `Response::HTTP_NETWORK_AUTHENTICATION_REQUIRED` |

For API-specific helpers that map every constant to a controller method and global function, see [API Response Helpers](./api-responses.md).

---

# Setting Headers

## Replace or Set Header

```php
$response->setHeader('X-App-Version', '1.0');
```

If the header exists, it will be replaced.

---

## Add Additional Header Values

```php
$response->addHeader('Cache-Control', 'no-cache');
```

This appends values instead of replacing them.

---

## Header Normalization

Headers are automatically normalized to proper HTTP format:

```
content-type → Content-Type
x-powered-by → X-Powered-By
```

You do not need to manually format casing.

---

# JSON Responses

Returning JSON is common in APIs.

```php
return (new Response())
    ->json(['status' => 'ok']);
```

Automatically:

* Sets `Content-Type: application/json`
* Encodes data safely
* Handles encoding errors

---

## Custom Status & Headers

```php
return (new Response())
    ->json(
        ['error' => 'Unauthorized'],
        401,
        ['X-Error-Code' => 'AUTH_001']
    );
```

---

---

# Redirect Responses

Redirect the client:

```php
return (new Response())
    ->redirect('/login');
```

Default status:

```
302 Found
```

---

## Custom Redirect Status

```php
return (new Response())
    ->redirect('/moved', 301);
```

Common redirect codes:

| Code | Meaning                               |
| ---- | ------------------------------------- |
| 301  | Permanent redirect                    |
| 302  | Temporary redirect                    |
| 303  | See Other                             |
| 307  | Temporary redirect (preserves method) |

---

---

# Caching Control

## Disable Caching

```php
$response->noCache();
```

Sets headers:

* `Cache-Control: no-store, no-cache`
* `Pragma: no-cache`
* `Expires: past date`

Recommended for:

* Authentication pages
* Sensitive data
* Admin panels

---

## Custom Cache Settings

```php
$response->setCache([
    'max_age' => 3600,
    'public'  => true,
]);
```

Supported options:

| Option          | Description              |
| --------------- | ------------------------ |
| `etag`          | Entity tag               |
| `last_modified` | DateTime or string       |
| `max_age`       | Cache lifetime (seconds) |
| `s_maxage`      | Shared cache lifetime    |
| `web`           | Adds the `web` directive |
| `private`       | Marks response private   |

---

## Setting Last Modified

```php
$response->setLastModified(new DateTime());
```

Automatically converted to UTC and formatted properly.

---

---

# Content Management

## Set Content

```php
$response->setContent('<h1>Hello</h1>');
```

Content must be a string.

---

## Overwriting Content

Calling `setContent()` replaces previous content.

---

---

# Fluent Interface

All setters return the response instance:

```php
return (new Response())
    ->setStatusCode(200)
    ->setHeader('X-App', 'Strux')
    ->setContent('OK');
```

Encourages clean, readable controller logic.

---

# PSR-7 Conversion

Internally, Strux converts the Response into a PSR-7 response before sending it to the client.

This ensures:

* Middleware compatibility
* Standards compliance
* Interoperability with external libraries

Developers rarely need to handle this directly.

---

# Emission

After conversion:

1. Headers are sent
2. Status code is set
3. Body is streamed to output
4. Execution ends

This process is handled automatically by the framework’s ResponseEmitter.

---

# Controller Best Practices

### Always Return a Response

```php
public function index(): Response
{
    return new Response('Welcome');
}
```

---

### Use Semantic Status Codes

| Scenario         | Status |
| ---------------- | ------ |
| Success          | 200    |
| Resource created | 201    |
| Validation error | 422    |
| Unauthorized     | 401    |
| Forbidden        | 403    |
| Not found        | 404    |
| Server error     | 500    |

---

### Keep Controllers Thin

Controllers should:

* Prepare data
* Return Response
* Avoid header manipulation logic where possible

Business logic belongs in services.

---

# Common Patterns

## API Endpoint

```php
return (new Response())
    ->json(['users' => $users]);
```

---

## Validation Failure

```php
use Strux\Component\Http\Response;

return (new Response())
    ->json(['errors' => $errors], Response::HTTP_UNPROCESSABLE_ENTITY);
```

For API controllers, prefer the semantic helper instead:

```php
return UnprocessableEntity($errors);
```

See [API Response Helpers](./api-responses.md) for the complete helper reference.

---

## Redirect After Form Submit

```php
return (new Response())
    ->redirect('/dashboard');
```

---

## No Cache Admin Page

```php
return (new Response('<h1>Admin</h1>'))
    ->noCache();
```

---

# Security Considerations

* Never expose stack traces in production.
* Use proper status codes.
* Avoid reflecting unescaped user input.
* Use `noCache()` for sensitive endpoints.

---

# Immutability & Safety

While the Response object itself is mutable during construction, once emitted:

* Headers cannot be changed
* Status cannot be altered
* Output buffering cannot be reversed

Always finalize the response before returning it.

---

# When to Use Response vs Return Raw Data

| Return Type | Result              |
| ----------- | ------------------- |
| `Response`  | Full control        |
| `array`     | Converted to JSON   |
| `string`    | Wrapped in Response |

For advanced behavior, always use `Response`.

---

# Summary

The Response object provides:

* Status control, including all standard `Response::HTTP_*` constants
* Header management
* JSON handling
* Redirects
* Cache configuration
* PSR-7 interoperability
* A foundation for `ApiResponse` and the global API helper functions

It is the final stage of the HTTP lifecycle and ensures your application communicates clearly, correctly, and securely with clients.