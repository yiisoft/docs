# Внедрение зависимостей и контейнер внедрения зависимостей

## Dependency injection

В ООП существует два способа повторного использования кода: наследование и
композиция.

Наследование — это просто:

```php
class Cache
{
    public function getCachedValue($key)
    {
        // ..
    }
}

class CachedWidget extends Cache
{
    public function render(): string
    {
        $output = $this->getCachedValue('cachedWidget');
        if ($output !== null) {
            return $output;
        }
        // ...        
    }
}
```

The issue here is that these two are becoming unnecessarily coupled or
inter-dependent, making them more fragile.

Есть способ справиться с этой проблемой — композиция:

```php
interface CacheInterface
{
    public function getCachedValue($key);
}

final class Cache implements CacheInterface
{
    public function getCachedValue($key)
    {
        // ..
    }
}

final class CachedWidget
{
    private CacheInterface $cache;

    public function __construct(CacheInterface $cache)
    {
        $this->cache = $cache;
    }
    
    public function render(): string
    {
        $output = $this->cache->getCachedValue('cachedWidget');
        if ($output !== null) {
            return $output;
        }
        // ...        
    }
}
```

We've avoided unnecessary inheritance and used `CacheInterface` in the
`CacheWidget` to reduce coupling.  You can replace the cache implementation
without changing `CachedWidget`. The fewer changes you make to
`CachedWidget`, the less likely you are to break it.

The `CacheInterface` here is a dependency: a contract our object needs to
function. In other words, our object depends on the contract.

Passing an object that implements a contract to another object
(`CachedWidget`) is a form of dependency injection.  There are many ways to
perform it:

- Внедрение через конструктор. Лучше всего подходит для обязательных
  зависимостей.
- Через метод. Лучше использовать для необязательных зависимостей.
- Property injection. Avoid it in PHP, except possibly for data transfer
  objects.

### Why use private properties

In the composition example, the class declares the `$cache` property as
`private`.

With composition, objects interact through well-defined interfaces. Keeping
properties private prevents direct access from other objects, which makes
the code easier to maintain and helps prevent mistakes.

This design choice provides several benefits:

- **Encapsulation**: Private properties with getters and setters allow you
  to control access and make future changes without breaking existing code.
- **Data integrity**: Setters can validate, normalize, or format values
  before storing them, ensuring properties contain valid data.
- **Immutability**: Private properties enable immutable object patterns
  where setter `with*()` methods return new instances rather than modifying
  the current one.
- **Flexibility**: You can create read-only or write-only properties or add
  additional logic to property access later.


## DI container

To inject dependencies manually, choose a place where you can create them
without affecting your unit tests.  This is usually an action handler you
don't plan to unit test. Create the dependencies there and pass them to the
classes that need them.

It works well when there are few dependencies overall and when there are no
nested dependencies. When there are many and each dependency has
dependencies itself, instantiating the whole hierarchy becomes a tedious
process, which requires lots of code and may lead to hardly debuggable
mistakes.

Additionally, lots of dependencies, such as certain third-party API
wrappers, are the same for any class using it.  So it makes sense to:

- Define how to instantiate such common dependencies.
- Instantiate them when required and only once per request.

Именно для этого нужны контейнеры зависимостей.

A dependency injection (DI) container is an object that knows how to
instantiate and configure objects and all objects they depend on.

Yii реализует DI-контейнер через пакет
[yiisoft/di](https://github.com/yiisoft/di) и
[yiisoft/injector](https://github.com/yiisoft/injector).

> [!NOTE]
> The container contains only shared instances. If you need a factory, use the dedicated
> [yiisoft/factory](https://github.com/yiisoft/factory) package.

> [!TIP]
> [Martin Fowler's article](https://martinfowler.com/articles/injection.html) has well
> explained why DI container is useful. Here we will mainly explain the usage of the DI container provided by Yii.

### Configuring container

Поскольку для создания нового объекта вам нужны его зависимости, вам следует
зарегестрировать их как можно раньше.
Вы можете сделать это в конфигурации приложения, `config/web.php`.
Например, для следующего сервиса:

```php
class MyService implements MyServiceInterface
{
    public function __construct(int $amount)
    {
    }

    public function setDiscount(int $discount): void
    {
    
    }
```

You could use the following configuration.

```php
return [
    MyServiceInterface::class => [
        'class' => MyService::class,
        '__construct()' => [42],
        'setDiscount()' => [10],
    ],
];
```

Это соответствует:

```php
$myService = new MyService(42);
$myService->setDiscount(10);
```

You can provide arguments with names as well:

```php
return [
    MyServiceInterface::class => [
        'class' => MyService::class,
        '__construct()' => ['amount' => 42],
        'setDiscount()' => ['discount' => 10],
    ],
];
```

Map interfaces to classes and specify how to configure each class. When a
constructor or another part of your application requests an interface, the
container creates and configures an instance of the corresponding class.

```php
final class MyAction
{
    public function __construct(
        private readonly MyServiceInterface $myService
    ) {
    }
    
    public function __invoke() 
    {
        $this->myService->doSomething();
    }
}
```

There are extra methods of declaring dependency configuration.

You can use a class name as the value if you don't need custom values and
the container can provide all the constructor dependencies.

```php
interface EngineInterface
{
    
}

final class EngineMarkOne implements EngineInterface
{
    public function __construct(CacheInterface $cache) {
    }   
}
```

In this example, if the container already has a cache definition, you only
need to specify the class name.

```php
return [
    // declare a class for an interface, resolve dependencies automatically
    EngineInterface::class => EngineMarkOne::class,
];
```

If you have a dependency that has public properties, you can configure it as
well.


```php
final class NameProvider
{
    public string $name;
}
```

Here's how to do it for the example above:

```php
NameProvider::class => [
    'class' => NameProvider::class, 
    '$name' => 'Alex',
],
```

In this example, you may notice `NameProvider` specified twice. The key is
what you may request as dependency and the value is how to create it.

You can use a closure if the configuration requires extra logic.

```php
MyServiceInterface::class => static function(ContainerInterface $container) {
    return new MyService($container->get('db'));
},
```

Additionally, to `ContainerInterface`, you can request any registered
service directly as a closure parameter.  The injector will automatically
resolve and inject these:

```php
MyServiceInterface::class => static function(ConnectionInterface $db) {
    return new MyService($db);
},
```

It's possible to use a static method call:

```php
MyServiceInterface::class => [MyFactory::class, 'create'],
```

Or an instance of an object:

```php
MyServiceInterface::class => new MyService(),
```

### Injecting dependencies properly

Directly referencing a container in a class is a bad idea since the code
becomes non-generic, coupled to the container interface and, what's worse,
dependencies are becoming hidden.  Because of that, Yii inverts the control
by automatically injecting objects from a container in some constructors and
methods based on method argument types.

В основном это делается в конструкторе и методе, обрабатывающем действие:

```php
use \Yiisoft\Cache\CacheInterface;

class MyController
{
    private CacheInterface $cache;

    public function __construct(CacheInterface $cache) {
        $this->cache = $cache;    
    }

    public function actionDashboard(RevenueReport $report)
    {
        $reportData = $this->cache->getOrSet('revenue_report', function() use ($report) {
            return $report->getData();               
        });

        return $this->render('dashboard', [
           'reportData' => $reportData,
        ]);
    }
}
```

[yiisoft/injector](https://github.com/yiisoft/injector) creates the action handler and calls its method.
It checks the parameter types of the constructor and method, gets the corresponding dependencies from the container,
and passes them as arguments. This process is called autowiring.

Autowiring also works for dependencies of dependencies. If you omit an
explicit dependency, the container first checks whether it can supply it. In
that case, you only need to declare the dependency.


## Ссылки

- [Inversion of Control Containers and the Dependency Injection pattern
  Мартина Фаулера](https://martinfowler.com/articles/injection.html)
