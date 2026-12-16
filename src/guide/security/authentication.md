# Authentication

Authentication verifies a user's identity and forms the basis of login. Typically, the user provides an identifier
such as a username or email address and a secret such as a password or access token.

Yii provides an authentication framework which wires up various components to support login. To use this framework,
you mainly need to do the following work:

* Configure the `Yiisoft\User\CurrentUser` service;
* Create a class implementing the `\Yiisoft\Auth\IdentityInterface` interface;
* Create a class implementing the `\Yiisoft\Auth\IdentityRepositoryInterface` interface;

To use the `Yiisoft\User\CurrentUser` service, install [yiisoft/user](https://github.com/yiisoft/user) package:

```shell
composer require yiisoft/user
```

## Configuring `Yiisoft\User\CurrentUser`

The `Yiisoft\User\CurrentUser` application service manages the user authentication status. It depends on
`Yiisoft\Auth\IdentityRepositoryInterface` that should return an instance of `\Yiisoft\Auth\IdentityInterface`
which has the actual authentication logic.

```php
use Yiisoft\Session\Session;
use Yiisoft\Session\SessionInterface;
use Yiisoft\Auth\IdentityRepositoryInterface;
use Yiisoft\Definitions\Reference;

return [
    // ...

    SessionInterface::class => [
        'class' => Session::class,
        '__construct()' => [
            $params['session']['options'] ?? [],
            $params['session']['handler'] ?? null,
        ],
    ],
    IdentityRepositoryInterface::class => IdentityRepository::class,
    CurrentUser::class => [
        'withSession()' => [Reference::to(SessionInterface::class)]
    ],
];
```

## Implementing`\Yiisoft\Auth\IdentityInterface`

The identity class must implement the `\Yiisoft\Auth\IdentityInterface` which has a single method:

* [[yii\web\IdentityInterface::getId()|getId()]]: it returns the ID of the user represented by this identity instance.

In the following example, an identity class is implemented as a pure PHP object.

```php
<?php

namespace App\User;

use Yiisoft\Auth\IdentityInterface;

final readonly class Identity implements IdentityInterface
{
    public function __construct(
        private string $id
    ) {
    }

    public function getId(): string
    {
        return $this->id;
    }
}
```

## Implementing`\Yiisoft\Auth\IdentityRepositoryInterface`

The identity repository class must implement the `\Yiisoft\Auth\IdentityRepositoryInterface` which has
the following methods:

* `findIdentity(string $id): ?IdentityInterface`: it looks for an instance of the identity
  class using the specified ID. This method is used when you need to keep the login status via session.
* `findIdentityByToken(string $token, string $type): ?IdentityInterface`: it looks for
  an instance of the identity class using the specified access token. This method is used when you need
  to authenticate a user by a single secret token (for example, in a stateless REST API).
  
A dummy implementation may look like the following:

```php
namespace App\User;

use App\User\Identity;
use \Yiisoft\Auth\IdentityInterface;
use \Yiisoft\Auth\IdentityRepositoryInterface;

final readonly class IdentityRepository implements IdentityRepositoryInterface
{
    private const USERS = [
      [
        'id' => 1,
        'token' => '12345'   
      ],
      [
        'id' => 42,
        'token' => '54321'
      ],  
    ];

    public function findIdentity(string $id) : ?IdentityInterface
    {
        foreach (self::USERS as $user) {
            if ((string)$user['id'] === $id) {
                return new Identity($id);            
            }
        }
        
        return null;
    }

    public function findIdentityByToken(string $token, string $type) : ?IdentityInterface
    {
        foreach (self::USERS as $user) {
             if ($user['token'] === $token) {
                 return new Identity((string)$user['id']);            
             }
         }
         
         return null;
    }
}
```

## Using `Yiisoft\User\CurrentUser`

You can use `Yiisoft\User\CurrentUser` service to get current user identity.
Like other services, it supports autowiring in the action handler's constructor or method.

```php
use Psr\Http\Message\ServerRequestInterface;
use Yiisoft\User\CurrentUser;

final readonly class SiteController
{
    public function __construct(private CurrentUser $user) {}

    public function index(ServerRequestInterface $request): ResponseInterface
    {
        if ($this->user->isGuest()) {
            // user is guest
        } else {
            $identity = $this->user->getIdentity();
            // do something based on identity
        }
    }
}
```

`isGuest()` determines if user is logged in or not. `getIdentity()` returns an instance of identity.

To log in a user, you may use the following code:

```php
$identity = $identityRepository->findByEmail($email);

/* @var $user \Yiisoft\User\CurrentUser */
$user->login($identity);
```

The `login()` method sets the identity to the User service.
It stores identity into session so user authentication status is maintained.

To log out a user, call

```php
/* @var $user \Yiisoft\User\CurrentUser */
$user->logout();
```

## Protecting Routes

Use `Yiisoft\Auth\Middleware\Authentication` to restrict access to a route to authenticated users.

First, configure the `Yiisoft\Auth\AuthenticationMethodInterface`:

```php
use Yiisoft\Auth\AuthenticationMethodInterface;
use Yiisoft\User\Method\WebAuth;

return [
    // ...
    AuthenticationMethodInterface::class => WebAuth::class,
];
```

Then, apply the `Yiisoft\Auth\Middleware\Authentication` middleware to a route:
 
```php
use Yiisoft\Auth\Middleware\Authentication;
 
Route::post('/create')
        ->middleware(Authentication::class)
        ->action([SiteController::class, 'create'])
        ->name('site/create')
```

 Or to a group of routes:

```php
use Yiisoft\Auth\Middleware\Authentication;

Group::create()
        ->middleware(Authentication::class)
        ->routes(
            Route::post('/create')
                ->action([SiteController::class, 'create'])
                ->name('site/create'),
            Route::put('/update/{id}')
                ->action([SiteController::class, 'update'])
                ->name('site/update')
        )
```

## Authentication Events

The user service raises a few events during the login and logout processes.


* `\Yiisoft\User\Event\BeforeLogin`: raised at the beginning of `login()`.
  If the event handler calls `invalidate()` on an event object, the login process will be canceled.
* `\Yiisoft\User\Event\AfterLogin`: raised after a successful login.
* `\Yiisoft\User\Event\BeforeLogout`: raised at the beginning of `logout()`.
  If the event handler calls `invalidate()` on an event object, the logout process will be canceled.
* `\Yiisoft\User\Event\AfterLogout`: raised after a successful logout.

You may respond to these events to implement features such as login audit, online user statistics. For example,
in the handler for `\Yiisoft\User\Event\AfterLogin`, you may record the login time and IP
address in the `user` database table.
