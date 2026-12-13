# 024 — Middleware

## Failure handlers

When developing HTTP middleware for a Yii package, define a dedicated
interface for each middleware that delegates failure handling. The failure
handler should implement this interface instead of
`Psr\Http\Server\RequestHandlerInterface`, which the middleware uses to
delegate to the next handler.

A dedicated interface lets applications configure the failure handler for
each middleware independently in the dependency injection container. For
example, an application can customize the response to an authentication
failure without changing how it handles an invalid CSRF token.

The following interface illustrates the [proposed change to
yiisoft/auth](https://github.com/yiisoft/auth/pull/101).

```php
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;

interface AuthenticationFailureHandlerInterface
{
    public function handle(ServerRequestInterface $request): ResponseInterface;
}
```

If the failure handler needs additional context, pass it as the second
argument to `handle()`.  For example, middleware that catches an exception
can pass it directly to the handler.

```php
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;

interface ThrowableHandlerInterface
{
    public function handle(ServerRequestInterface $request, \Throwable $throwable): ResponseInterface;
}
```
