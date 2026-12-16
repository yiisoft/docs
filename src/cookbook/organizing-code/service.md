# Service components

Application may get complicated, so it makes sense to extract focused parts of business logic
or infrastructure into service components. They're typically injected into other components or action handlers.
It's usually done via autowiring:

```php
public function actionIndex(CurrentRoute $route, MyService $myService): ResponseInterface
{
    $id = $route->getArgument('id');
    
    // ...
    $extraData = $myService->getExtraData($id);
    
    // ...
}
```

Yii3 doesn't technically imply any limitations on how you build services. In general, there's no need to extend from
a base class or implement a certain interface:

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

Services either perform a task or return data. You can create a service once, put it in a DI container,
and reuse it many times. For this reason, keep both the service and its dependencies stateless.
You can use the PHP `readonly` keyword at the class level to help with this.

## Service dependencies and configuration

Always declare all dependencies on other services in `__construct()`. This makes the service ready to use
as soon as you create it. Too many dependencies can indicate that the service does too much.

- After the service is created, it shouldn't be re-configured in runtime.
- DI container instance usually **shouldn't** be injected as a dependency. Prefer concrete interfaces.
- In case of complicated or "heavy" initialization, try to postpone it until the service method is called.  

Pass configuration values as constructor arguments too. You can group related values into value objects.
For example, a database connection usually requires a DSN string, a username, and a password.
You can combine these three values in a `Dsn` class.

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
        // check DSN validity    
    }
}
```

## Service methods

Service method usually does something. It could be a simple thing repeated exactly, but usually it depends on the
context. For example:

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

This service saves posts to persistent storage such as a database. The storage object stays the same,
so you inject it through the constructor. The post can change with each call, so you pass it as a method argument.

## Is everything a service?

Often it makes sense to choose another class type to place your code into. Check:

- Repository
- Widget
- [Middleware](../../guide/structure/middleware.md)
- Entity
