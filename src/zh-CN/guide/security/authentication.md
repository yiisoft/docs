# 认证

Authentication verifies a user's identity and forms the basis of
login. Typically, the user provides an identifier such as a username or
email address and a secret such as a password or access token.

Yii 提供了一个认证框架，它连接各种组件以支持登录。要使用此框架，您主要需要执行以下工作：

* 配置 `Yiisoft\User\CurrentUser` 服务；
* 创建一个实现 `\Yiisoft\Auth\IdentityInterface` 接口的类；
* 创建一个实现 `\Yiisoft\Auth\IdentityRepositoryInterface` 接口的类；

要使用 `Yiisoft\User\CurrentUser` 服务，请安装
[yiisoft/user](https://github.com/yiisoft/user) 包：

```shell
composer require yiisoft/user
```

## 配置 `Yiisoft\User\CurrentUser`

`Yiisoft\User\CurrentUser` 应用服务管理用户认证状态。它依赖于
`Yiisoft\Auth\IdentityRepositoryInterface`，该接口应返回一个包含实际认证逻辑的
`\Yiisoft\Auth\IdentityInterface` 实例。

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

身份类必须实现 `\Yiisoft\Auth\IdentityInterface` 接口，该接口只有一个方法：

* [[yii\web\IdentityInterface::getId()|getId()]]：它返回此身份实例所代表的用户的 ID。

The following example uses a plain PHP object to represent an identity.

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

身份仓库类必须实现 `\Yiisoft\Auth\IdentityRepositoryInterface` 接口，该接口具有以下方法：

* `findIdentity(string $id): ?IdentityInterface`: it looks for an instance
  of the identity class using the specified ID. Use this method to maintain
  the login status across requests through a session.
* `findIdentityByToken(string $token, string $type): ?IdentityInterface`: it
  looks for an instance of the identity class using the specified access
  token. Use this method when you need to authenticate a user by a single
  secret token (for example, in a stateless REST API).
  
一个示例实现可能如下所示：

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

## 使用 `Yiisoft\User\CurrentUser`

You can use `Yiisoft\User\CurrentUser` service to get current user
identity.  Like other services, it supports autowiring in the action
handler's constructor or method.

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

`isGuest()` tells you whether the user is a guest. `getIdentity()` returns
the user's identity object.

要登录用户，您可以使用以下代码：

```php
$identity = $identityRepository->findByEmail($email);

/* @var $user \Yiisoft\User\CurrentUser */
$user->login($identity);
```

The `login()` method sets the identity to the User service.  It stores the
identity in the session to maintain the user's authentication status.

要注销用户，请调用

```php
/* @var $user \Yiisoft\User\CurrentUser */
$user->logout();
```

## 保护路由

Use `Yiisoft\Auth\Middleware\Authentication` to restrict access to a route
to authenticated users.

首先，配置 `Yiisoft\Auth\AuthenticationMethodInterface`：

```php
use Yiisoft\Auth\AuthenticationMethodInterface;
use Yiisoft\User\Method\WebAuth;

return [
    // ...
    AuthenticationMethodInterface::class => WebAuth::class,
];
```

然后，将 `Yiisoft\Auth\Middleware\Authentication` 中间件应用到路由：
 
```php
use Yiisoft\Auth\Middleware\Authentication;
 
Route::post('/create')
        ->middleware(Authentication::class)
        ->action([SiteController::class, 'create'])
        ->name('site/create')
```

 或应用到一组路由：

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

用户服务在登录和注销过程中会触发一些事件。


* `\Yiisoft\User\Event\BeforeLogin`: raised at the beginning of `login()`.
  The event handler can cancel login by calling `invalidate()` on the event
  object.
* `\Yiisoft\User\Event\AfterLogin`：在成功登录后触发。
* `\Yiisoft\User\Event\BeforeLogout`: raised at the beginning of
  `logout()`.  The event handler can cancel logout by calling `invalidate()`
  on the event object.
* `\Yiisoft\User\Event\AfterLogout`：在成功注销后触发。

您可以响应这些事件来实现登录审计、在线用户统计等功能。例如，在 `\Yiisoft\User\Event\AfterLogin` 的处理器中，您可以在
`user` 数据库表中记录登录时间和 IP 地址。
