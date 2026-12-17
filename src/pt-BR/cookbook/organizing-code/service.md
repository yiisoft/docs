# Componentes de serviço

As your application grows, move focused pieces of business logic or
infrastructure code into service components.  You can then inject these
services into other components or action handlers, usually through
autowiring.

```php
public function actionIndex(CurrentRoute $route, MyService $myService): ResponseInterface
{
    $id = $route->getArgument('id');
    
    // ...
    $extraData = $myService->getExtraData($id);
    
    // ...
}
```

Tecnicamente, o Yii3 não impõe nenhuma limitação sobre como você constrói
serviços. Em geral, não é preciso estender uma classe base nem implementar
uma interface específica:

```php
final readonly class MyService
{
    public function __construct(
        private ExtraDataStorage $extraDataStorage
    )
    {
    }

    public function getExtraData(string $id): array
    {
        return $this->extraDataStorage->get($id);
    }
}
```

Services either perform a task or return data. You can create a service
once, put it in a DI container, and reuse it many times. For this reason,
keep both the service and its dependencies stateless.  You can use the PHP
`readonly` keyword at the class level to help with this.

## Dependências e configuração de serviços

Always declare all dependencies on other services in `__construct()`. This
makes the service ready to use as soon as you create it. Too many
dependencies can indicate that the service does too much.

- Once you create a service, avoid reconfiguring it at runtime.
- You usually **shouldn't** inject the DI container as a dependency. Prefer
  concrete interfaces.
- If initialization is complex or expensive, try to defer it until the first
  call to the service method.

Pass configuration values as constructor arguments too. You can group
related values into value objects.  For example, a database connection
usually requires a DSN string, a username, and a password.  You can combine
these three values in a `Dsn` class.

```php
final readonly class Dsn
{
    public function __construct(
        public string $dsn,
        public string $username,
        public string $password
    )
    {
        if (!$this->isValidDsn($dsn)) {
            throw new \InvalidArgumentException('DSN provided is not valid.');
        }
    }
    
    private function isValidDsn(string $dsn): bool
    {
        // verifica se o DSN é válido    
    }
}
```

## Métodos de serviço

Um método de serviço geralmente faz alguma coisa. Pode ser algo simples
repetido exatamente igual, mas normalmente depende do contexto. Por exemplo:

```php
final readonly class PostPersister
{
    public function __construct(
        private Storage $db
    )
    {
    }
    
    public function persist(Post $post)
    {
        $this->db->insertOrUpdate('post', $post);    
    }
}
```

This service saves posts to persistent storage such as a database. The
storage object stays the same, so you inject it through the constructor. The
post can change with each call, so you pass it as a method argument.

## Tudo é um serviço?

Muitas vezes faz sentido escolher outro tipo de classe para colocar seu
código. Confira:

- Repositório
- Widget
- [Middleware](../../guide/structure/middleware.md)
- Entidade
