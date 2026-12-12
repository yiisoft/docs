# Desativando a proteção CSRF

## How CSRF protection works {#what-is-csrf-protection}

A browser can send a user's session cookie with a request that another site
initiates.  To prevent cross-site request forgery (CSRF), Yii's
`CsrfTokenMiddleware` checks for a token that the other site can't read. By
default, the middleware skips this check for `GET`, `HEAD`, and `OPTIONS`.
Use these methods only for operations that don't change application state.

See [Avoiding CSRF](../guide/security/best-practices.md#avoiding-csrf) for
more details.

## Quando desativar a proteção CSRF

Keep CSRF protection on browser forms, including login forms, and on any
route that accepts credentials the browser sends automatically. This
includes JSON APIs that accept a session cookie, even if they also accept a
bearer token.

You can omit the CSRF token check when the route requires credentials that
the client supplies explicitly and ignores browser credentials. Examples
include:

- An API that requires a bearer token in the `Authorization` header.
- A server-to-server endpoint that requires an API key in a custom header.
- A [webhook endpoint](handling-webhooks.md) that verifies the sender's
  signature.

## Como desativar a proteção CSRF

The [Yii application template](https://github.com/yiisoft/app) runs
`CsrfTokenMiddleware` before the router.  A route can't skip middleware that
has already run. To make an exception for one route, move the check to the
router in the same change:

1. In `config/web/di/application.php`, remove `CsrfTokenMiddleware::class`
   from the `withMiddlewares()` list and remove the unused `use
   Yiisoft\Csrf\CsrfTokenMiddleware;` import.
2. In `config/common/routes.php`, apply `CsrfTokenMiddleware` to the group
   containing your routes.  Call `disableMiddleware()` on the route that
   uses separate authentication.

For example, suppose `UpdateProfileAction` handles a browser form and
`ImportAction` requires an API key.  Replace the example actions with your
own.

```php
<?php

declare(strict_types=1);

use App\Web\ImportAction;
use App\Web\UpdateProfileAction;
use Yiisoft\Csrf\CsrfTokenMiddleware;
use Yiisoft\Router\Group;
use Yiisoft\Router\Route;

return [
    Group::create()
        ->middleware(CsrfTokenMiddleware::class)
        ->routes(
            Route::post('/profile')
                ->action(UpdateProfileAction::class)
                ->name('profile/update'),
            Route::post('/import')
                ->disableMiddleware(CsrfTokenMiddleware::class)
                ->action(ImportAction::class)
                ->name('import'),
        ),
];
```

New routes in this group inherit CSRF protection. Routes outside the group
don't. If you have other groups that need protection, add the middleware to
each of them.

Check that a form submission without a CSRF token fails. For the import
route, check that a valid session cookie alone never grants access and that
a valid API key works without a CSRF token.
