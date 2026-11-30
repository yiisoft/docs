# Middleware

## Failure Handlers

Each middleware may have its own failure handler interface. A failure handler should **not** implement `RequestHandlerInterface` because it is specific to the middleware. Create a separate failure handler interface for each middleware.

### Example

```php
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;

interface AuthenticationFailureHandlerInterface
{
    public function handle(ServerRequestInterface $request): ResponseInterface;
}
```

When a failure handler needs additional context, a second parameter can be added:

```php
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Throwable;

interface ThrowableHandlerInterface
{
    public function create(ServerRequestInterface $request, Throwable $throwable): ResponseInterface;
}
```

Refer to the [auth package PR](https://github.com/yiisoft/auth/pull/101) for an example implementation.
