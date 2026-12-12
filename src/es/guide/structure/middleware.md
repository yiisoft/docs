# Middleware

Middleware runs after your application receives an HTTP request and before
it sends the response.  It can inspect or modify the incoming request, the
outgoing response, or both.

Yii organizes middleware into a stack. The middleware dispatcher passes the
request to the first middleware.  Each middleware can do one of two things:

- Pass the request on. Middleware can do work before it delegates, after it
  receives the response, or both.  For example, it can start a timer before
  passing the request on and log the elapsed time when the response returns.
- Return a response directly and skip the rest of the stack.

![Middleware](/images/guide/middleware.svg)

Think of middleware as layers that wrap one another. The request travels
from the outside in, and the response travels from the inside out.

In the diagrams, the first middleware wraps the second, and the second wraps
the action.  When the action returns a response, the second middleware can
modify it before the first middleware receives it.

![Middleware](/images/guide/middleware_alternative.svg)

## Usar middlewares

You can use any middleware that implements
[PSR-15](https://www.php-fig.org/psr/psr-15/) with Yii.  To run middleware
only for requests that match a particular route, add it to the route in the
router configuration.

For example, the `middlewares/http-authentication` package provides
middleware for HTTP basic authentication.  To protect the `/basic-auth`
route, first run `composer require middlewares/http-authentication` in the
application root directory.

Ahora registra el middleware en la configuración del contenedor DI,
`config/web.php`:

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

En `config/routes.php`, añade una nueva ruta:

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

The router is part of the application's middleware stack.  When it matches
`GET /basic-auth`, it passes the request through the route's own middleware
stack.  Yii treats the action as the last middleware in this stack. The call
to `prependMiddleware()` puts `BasicAuthentication` before
`SiteController::auth()`.

If authentication fails, `BasicAuthentication` returns a response without
calling the action.  If authentication succeeds, the middleware passes the
username to the action in the `username` request attribute:

```php
public function auth(ServerRequestInterface $request): ResponseInterface
{
    $response = $this->responseFactory->createResponse();
    $response->getBody()->write('Hi ' . $request->getAttribute('username'));
    return $response;
}
```

To require authentication for the entire application, register
`BasicAuthentication` before the router in `config/web/di/application.php`
instead of adding it to individual routes.  This way, the middleware checks
credentials even when no route matches the request.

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
                            CsrfTokenMiddleware::class,
                            Router::class,
                        ]
                    );
            }),
            'fallbackHandler' => Reference::to(NotFoundHandler::class),
        ],
    ],
];
```

## Crear tu propio middleware

Use middleware to run logic before or after an action, such as checking
credentials or adding a response header.  Implement
`Psr\Http\Server\MiddlewareInterface` from
[PSR-15](https://www.php-fig.org/psr/psr-15/)  and define its `process()`
method. The request and response use
[PSR-7](https://www.php-fig.org/psr/psr-7/) interfaces.

```php
public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface;
```

Yii passes the incoming request and a request handler to `process()`.
**Your middleware decides whether to continue.** The handler lets you pass
the request to the rest of the stack without knowing which middleware comes
next. You don't need to create `$handler` yourself.

For example, authentication middleware can check the credentials and decide
what to do:

- If the credentials are missing or invalid, return a `401 Unauthorized`
  response without calling `$handler`.  The action never runs.
- If the credentials are valid, call `$handler->handle($request)`. Return
  the response unchanged or modify it first.

Yii wraps each middleware in a request handler. Calling `handle()` invokes
the next middleware's `process()` method.  If no middleware remains, Yii
passes the fallback handler as `$handler`.

> [!NOTE]
> **When would you write a request handler?** For example, to customize the response when no route matches,
> implement `Psr\Http\Server\RequestHandlerInterface` and register your class as the application's fallback handler.
> The Yii application template uses `NotFoundHandler` for this purpose. Its `handle()` method receives only the request
> and returns a `404 Not Found` response. At this point, there's no more middleware to call.

### Formar una respuesta directamente

To create a response without calling the handler, inject a response factory
through the constructor:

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

### Delegating to the request handler

If your middleware has nothing to do for a particular request, delegate to
the supplied request handler and return its response unchanged. For example,
middleware that checks file uploads can skip its checks when the request
contains no files.

```php
public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface
{
    return $handler->handle($request);    
}
```

Si necesitas pasar datos al siguiente middleware, puedes usar los atributos
de la solicitud:

```php
$request = $request->withAttribute('answer', 42);
return $handler->handle($request);
``` 

Para obtenerlos en el siguiente middleware:

```php
$answer = $request->getAttribute('answer');
```

### Modifying the response

To modify a response after an action or another middleware creates it, call `$handler->handle($request)`
and work with the response it returns. For example, you can add CORS headers or compress the body with gzip.

Use `withHeader()` to add or replace a response header.

To tell browsers to respect the declared content type, create
`src/Web/Middleware/SecurityHeadersMiddleware.php` in the Yii application
template:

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

PSR-7 responses are immutable. `withHeader()` returns a new response and
leaves `$response` unchanged.  Return the new response from `process()` to
keep the header.

In `config/web/di/application.php`, import
`App\Web\Middleware\SecurityHeadersMiddleware` and add it immediately before
`Router::class` in the `withMiddlewares()` list:

```php
// ...
SecurityHeadersMiddleware::class,
Router::class,
```

The request reaches `SecurityHeadersMiddleware` before the router. Once the
router returns a response, the middleware adds the header. If an earlier
middleware returns a response without delegating,
`SecurityHeadersMiddleware` never runs.

To check the result, open the Network tab in your browser’s developer tools
and reload the page.  Select the page request and look for
`X-Content-Type-Options: nosniff` in the response headers.

> [!NOTE]
> If you change the response body, use `withBody()` to supply a new stream. Remove or recalculate headers
> such as `Content-Length`, `ETag`, and `Content-Digest` that describe the original body.
> For large responses, process the stream in chunks or let the web server handle compression
> to avoid loading the entire body into memory.
