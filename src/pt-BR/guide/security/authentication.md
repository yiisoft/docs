# Autenticação

Authentication verifies a user's identity and forms the basis of
login. Typically, the user provides an identifier such as a username or
email address and a secret such as a password or access token.

O Yii fornece um framework de autenticação que conecta vários componentes
para dar suporte ao login. Para usar esse framework, você precisa
basicamente fazer o seguinte:

* Configurar o serviço `Yiisoft\User\CurrentUser`;
* Criar uma classe que implementa a interface
  `\Yiisoft\Auth\IdentityInterface`;
* Criar uma classe que implementa a interface
  `\Yiisoft\Auth\IdentityRepositoryInterface`;

Para usar o serviço `Yiisoft\User\CurrentUser`, instale o pacote
[yiisoft/user](https://github.com/yiisoft/user):

```shell
composer require yiisoft/user
```

## Configurando `Yiisoft\User\CurrentUser`

O serviço de aplicação `Yiisoft\User\CurrentUser` gerencia o estado de
autenticação do usuário. Ele depende de
`Yiisoft\Auth\IdentityRepositoryInterface`, que deve retornar uma instância
de `\Yiisoft\Auth\IdentityInterface` contendo a lógica de autenticação de
fato.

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

## Implementando`\Yiisoft\Auth\IdentityInterface`

A classe de identidade deve implementar a `\Yiisoft\Auth\IdentityInterface`,
que tem um único método:

* [[yii\web\IdentityInterface::getId()|getId()]]: retorna o ID do usuário
  representado por esta instância de identidade.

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

## Implementando`\Yiisoft\Auth\IdentityRepositoryInterface`

A classe de repositório de identidades deve implementar a
`\Yiisoft\Auth\IdentityRepositoryInterface`, que tem os seguintes métodos:

* `findIdentity(string $id): ?IdentityInterface`: it looks for an instance
  of the identity class using the specified ID. Use this method to maintain
  the login status across requests through a session.
* `findIdentityByToken(string $token, string $type): ?IdentityInterface`: it
  looks for an instance of the identity class using the specified access
  token. Use this method when you need to authenticate a user by a single
  secret token (for example, in a stateless REST API).
  
Uma implementação fictícia pode ficar assim:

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

## Usando `Yiisoft\User\CurrentUser`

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
            // o usuário é visitante
        } else {
            $identity = $this->user->getIdentity();
            // faça algo com base na identidade
        }
    }
}
```

`isGuest()` tells you whether the user is a guest. `getIdentity()` returns
the user's identity object.

Para fazer o login de um usuário, você pode usar o seguinte código:

```php
$identity = $identityRepository->findByEmail($email);

/* @var $user \Yiisoft\User\CurrentUser */
$user->login($identity);
```

The `login()` method sets the identity to the User service.  It stores the
identity in the session to maintain the user's authentication status.

Para fazer o logout de um usuário, chame

```php
/* @var $user \Yiisoft\User\CurrentUser */
$user->logout();
```

## Protegendo rotas

Use `Yiisoft\Auth\Middleware\Authentication` to restrict access to a route
to authenticated users.

Primeiro, configure a `Yiisoft\Auth\AuthenticationMethodInterface`:

```php
use Yiisoft\Auth\AuthenticationMethodInterface;
use Yiisoft\User\Method\WebAuth;

return [
    // ...
    AuthenticationMethodInterface::class => WebAuth::class,
];
```

Depois, aplique o middleware `Yiisoft\Auth\Middleware\Authentication` a uma
rota:
 
```php
use Yiisoft\Auth\Middleware\Authentication;
 
Route::post('/create')
        ->middleware(Authentication::class)
        ->action([SiteController::class, 'create'])
        ->name('site/create')
```

 Ou a um grupo de rotas:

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

## Eventos de autenticação

O serviço de usuário dispara alguns eventos durante os processos de login e
logout.


* `\Yiisoft\User\Event\BeforeLogin`: raised at the beginning of `login()`.
  The event handler can cancel login by calling `invalidate()` on the event
  object.
* `\Yiisoft\User\Event\AfterLogin`: disparado após um login bem-sucedido.
* `\Yiisoft\User\Event\BeforeLogout`: raised at the beginning of
  `logout()`.  The event handler can cancel logout by calling `invalidate()`
  on the event object.
* `\Yiisoft\User\Event\AfterLogout`: disparado após um logout bem-sucedido.

Você pode responder a esses eventos para implementar recursos como auditoria
de login ou estatísticas de usuários online. Por exemplo, no handler de
`\Yiisoft\User\Event\AfterLogin`, você pode registrar o horário e o endereço
IP do login na tabela `user` do banco de dados.
