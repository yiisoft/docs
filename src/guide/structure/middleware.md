# Middleware

Yii uses [PSR-7](https://www.php-fig.org/psr/psr-7/) interfaces for HTTP requests and responses
and [PSR-15](https://www.php-fig.org/psr/psr-15/) interfaces for request handlers and middleware.

When your application receives a request, the middleware dispatcher calls the first middleware in the chain.
Each middleware can do one of two things:

- Pass the request to the next handler. The middleware can modify the request before the call or the response afterward.
- Return a response directly and skip the rest of the chain.

![Middleware](/images/guide/middleware.svg)

The next diagram shows the same chain from another perspective. Each middleware wraps the next handler.

![Middleware](/images/guide/middleware_alternative.svg)

## Using middleware

You can use any middleware that implements [PSR-15](https://www.php-fig.org/psr/psr-15/) with Yii.
For example, to protect a single route with HTTP basic authentication, attach the middleware to that route.

First, run `composer require middlewares/http-authentication` in the application root directory.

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

When a client requests `/basic-auth`, the middleware checks the credentials before the router calls the action.
If authentication succeeds, the action can read the username from the request:

```php
public function auth(ServerRequestInterface $request): ResponseInterface
{
    $response = $this->responseFactory->createResponse();
    $response->getBody()->write('Hi ' . $request->getAttribute('username'));
    return $response;
}
```

The middleware stores the username in the `username` request attribute.

To apply middleware to all routes, add it to the middleware list in `config/web/di/application.php`:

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

To pass the request along without changing it, return the response from the next handler:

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

Call `$handler->handle($request)` to get the response from the next handler.
Then use `withHeader()` to add or replace a response header.

For example, to tell browsers to respect the declared content type, create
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
> such as `Content-Length` and `ETag` that describe the original body. For large responses, process the
> stream in chunks to avoid loading the entire body into memory.
