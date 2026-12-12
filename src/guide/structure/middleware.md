# Middleware

Yii uses [PSR-7](https://www.php-fig.org/psr/psr-7/) interfaces for HTTP requests and responses
and [PSR-15](https://www.php-fig.org/psr/psr-15/) interfaces for request handlers and middleware.

A Yii application handles HTTP requests through a chain of one or more middleware.
The middleware dispatcher passes the request to the first middleware in the chain.
Each middleware can do one of two things:

- Pass the request to the next handler and do work before the call, after it, or both.
  For example, middleware can start a timer before the call and log the elapsed time afterward.
- Return a response directly and skip the rest of the chain.

![Middleware](/images/guide/middleware.svg)

Each middleware wraps the next handler. The request travels through the chain in order,
and the response travels back in reverse order. In the diagrams, the first middleware calls the second,
which calls the action. The second middleware gets the response first.

![Middleware](/images/guide/middleware_alternative.svg)

## Using middleware

You can use any middleware that implements [PSR-15](https://www.php-fig.org/psr/psr-15/) with Yii.
To run middleware only for requests that match a particular route, add it to the route in the router configuration.

For example, the `middlewares/http-authentication` package provides middleware for HTTP basic authentication.
To protect the `/basic-auth` route, first run `composer require middlewares/http-authentication`
in the application root directory.

Now register the middleware in DI container configuration `config/web.php`:

```php
<?php
\Middlewares\BasicAuthentication::class => [
    'class' => \Middlewares\BasicAuthentication::class,
    '__construct()' => [
        'users' => [
            'foo' => 'bar',
        ],
    ],
    'realm()' => ['Access to the staging site via basic auth'],
    'attribute()' => ['username'],
],
```

In the `config/routes.php`, add new route:

```php
<?php

declare(strict_types=1);

use Yiisoft\Router\Route;
use App\Controller\SiteController;
use Middlewares\BasicAuthentication;


return [
    //...
    Route::get('/basic-auth')
        ->action([SiteController::class, 'auth'])
        ->name('site/auth')
        ->prependMiddleware(BasicAuthentication::class)
];
```

The router itself acts as middleware in the application chain.
When it matches `GET /basic-auth`, it passes the request through the route's own middleware chain.
Yii treats the action as the last middleware in this chain. The call to `prependMiddleware()` puts
`BasicAuthentication` before `SiteController::auth()`.

If authentication fails, `BasicAuthentication` returns a response without calling the action.
If authentication succeeds, the middleware passes the username to the action in the `username` request attribute:

```php
public function auth(ServerRequestInterface $request): ResponseInterface
{
    $response = $this->responseFactory->createResponse();
    $response->getBody()->write('Hi ' . $request->getAttribute('username'));
    return $response;
}
```

To require authentication for the entire application, register `BasicAuthentication` before the router
in `config/web/di/application.php` instead of adding it to individual routes.
This way, the middleware checks credentials even when no route matches the request.

```php
return [
    Yiisoft\Yii\Http\Application::class => [
        '__construct()' => [
            'dispatcher' => DynamicReference::to(static function (Injector $injector) {
                return ($injector->make(MiddlewareDispatcher::class))
                    ->withMiddlewares(
                        [
                            ErrorCatcher::class,
                            BasicAuthentication::class,
                            SessionMiddleware::class,
                            CsrfMiddleware::class,
                            Router::class,
                        ]
                    );
            }),
            'fallbackHandler' => Reference::to(NotFoundHandler::class),
        ],
    ],
];
```

## Creating your own middleware

To create middleware, you need to implement a single `process` method of `Psr\Http\Server\MiddlewareInterface`:

```php
public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface;
```

There are multiple ways to handle a request, and choosing one depends on what the middleware should achieve.

### Forming a response directly

To respond directly, one needs a response factory passed via constructor:

```php
<?php
declare(strict_types=1);

use Psr\Http\Message\ResponseFactoryInterface;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\MiddlewareInterface;
use Psr\Http\Server\RequestHandlerInterface;

final readonly class RespondingMiddleware implements MiddlewareInterface
{
    public function __construct(
        private ResponseFactoryInterface $responseFactory
    )
    {
    }

    public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface
    {
        $response = $this->responseFactory->createResponse();
        $response->getBody()->write('Hello!');
        return $response;
    }
}
```

### Delegating handling to the next middleware

If your middleware has nothing to do for a particular request, pass it to the next handler.
For example, middleware that checks file uploads can skip its checks when the request contains no files.
Return the next handler's response unchanged:

```php
public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface
{
    return $handler->handle($request);    
}
```

In case you need to pass data to the next middleware, you can use request attributes:

```php
$request = $request->withAttribute('answer', 42);
return $handler->handle($request);
``` 

To get it in the next middleware:

```php
$answer = $request->getAttribute('answer');
```

### Modifying the response

To modify a response after an action or another middleware creates it, call `$handler->handle($request)`
and work with the response it returns. For example, you can add CORS headers or compress the body with gzip.

Use `withHeader()` to add or replace a response header.

To tell browsers to respect the declared content type, create
`src/Web/Middleware/SecurityHeadersMiddleware.php` in the Yii application template:

```php
<?php

declare(strict_types=1);

namespace App\Web\Middleware;

use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\MiddlewareInterface;
use Psr\Http\Server\RequestHandlerInterface;

final readonly class SecurityHeadersMiddleware implements MiddlewareInterface
{
    public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface
    {
        $response = $handler->handle($request);

        return $response->withHeader('X-Content-Type-Options', 'nosniff');
    }
}
```

PSR-7 responses are immutable. `withHeader()` returns a new response and leaves `$response` unchanged.
Return the new response from `process()` to keep the header.

In `config/web/di/application.php`, import `App\Web\Middleware\SecurityHeadersMiddleware` and add it
immediately before `Router::class` in the `withMiddlewares()` list:

```php
// ...
SecurityHeadersMiddleware::class,
Router::class,
```

The request reaches `SecurityHeadersMiddleware` before the router. Once the router returns a response,
the middleware adds the header. If an earlier middleware returns a response without calling the next
handler, the response skips `SecurityHeadersMiddleware`.

To check the result, open the Network tab in your browser’s developer tools and reload the page.
Select the page request and look for `X-Content-Type-Options: nosniff` in the response headers.

> [!NOTE]
> If you change the response body, use `withBody()` to supply a new stream. Remove or recalculate headers
> such as `Content-Length`, `ETag`, and `Content-Digest` that describe the original body.
> For large responses, process the stream in chunks or let the web server handle compression
> to avoid loading the entire body into memory.
