# 依赖注入和容器

## Dependency injection

在面向对象编程中，有两种重用代码的方式：继承和组合。

继承很简单：

```php
class Cache
{
    public function getCachedValue($key)
    {
        // ..
    }
}

final readonly class CachedWidget extends Cache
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

这里的问题是这两者变得不必要地耦合或相互依赖，使它们更加脆弱。

另一种处理方式是组合：

```php
interface CacheInterface
{
    public function getCachedValue($key);
}

final readonly class Cache implements CacheInterface
{
    public function getCachedValue($key)
    {
        // ..
    }
}

final readonly class CachedWidget
{
    public function __construct(
        private CacheInterface $cache
    )
    {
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

这里的 `CacheInterface` 是一个依赖：我们的对象需要运行的契约。换句话说，我们的对象依赖于这个契约。

Passing an object that implements a contract to another object
(`CachedWidget`) is a form of dependency injection.  There are many ways to
perform it:

- 构造函数注入。最适合强制性依赖。
- 方法注入。最适合可选依赖。
- Property injection. Avoid it in PHP, except possibly for data transfer
  objects.

### Why use private properties

In the composition example, the class declares the `$cache` property as
`private`.

With composition, objects interact through well-defined interfaces. Keeping
properties private prevents direct access from other objects, which makes
the code easier to maintain and helps prevent mistakes.

这种设计选择提供了几个好处：

- **Encapsulation**: Private properties with getters and setters allow you
  to control access and make future changes without breaking existing code.
- **数据完整性**：Setter 可以在存储值之前验证、规范化或格式化值，确保属性包含有效数据。
- **不可变性**：私有属性启用不可变对象模式，其中 setter `with*()` 方法返回新实例而不是修改当前实例。
- **灵活性**：您可以创建只读或只写属性，或稍后向属性访问添加额外的逻辑。


## DI container

To inject dependencies manually, choose a place where you can create them
without affecting your unit tests.  This is usually an action handler you
don't plan to unit test. Create the dependencies there and pass them to the
classes that need them.

当总体依赖很少且没有嵌套依赖时，它运行良好。当有很多依赖并且每个依赖本身都有依赖时，实例化整个层次结构变成一个繁琐的过程，需要大量代码，并可能导致难以调试的错误。

此外，许多依赖（例如某些第三方 API 包装器）对于使用它的任何类都是相同的。因此，有必要：

- 定义如何实例化这些常见依赖。
- 在需要时实例化它们，并且每个请求只实例化一次。

这就是依赖容器的用途。

依赖注入（DI）容器是一个知道如何实例化和配置对象以及它们所依赖的所有对象的对象。

Yii 通过 [yiisoft/di](https://github.com/yiisoft/di) 包和
[yiisoft/injector](https://github.com/yiisoft/injector) 包提供 DI 容器功能。

> [!NOTE]
> 容器仅包含共享实例。如果您需要工厂，请使用专用的
> [yiisoft/factory](https://github.com/yiisoft/factory) 包。

> [!TIP]
> [Martin Fowler 的文章](https://martinfowler.com/articles/injection.html) 很好地
> 解释了为什么 DI 容器有用。这里我们将主要解释 Yii 提供的 DI 容器的使用。

### Configuring container

因为要创建新对象需要其依赖，所以您应该尽早注册它们。您可以在应用程序配置 `config/web.php` 中执行此操作。对于以下服务：

```php
final class MyService implements MyServiceInterface
{
    public function __construct(int $amount)
    {
    }

    public function setDiscount(int $discount): void
    {
    
    }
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

这等同于以下内容：

```php
$myService = new MyService(42);
$myService->setDiscount(10);
```

您也可以提供带名称的参数：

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

还有其他声明依赖配置的方法。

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

如果您有一个具有公共属性的依赖，您也可以配置它。


```php
final class NameProvider
{
    public string $name;
}
```

以下是上面示例的操作方法：

```php
NameProvider::class => [
    'class' => NameProvider::class, 
    '$name' => 'Alex',
],
```

在此示例中，您可能会注意到 `NameProvider` 被指定了两次。键是您可以请求作为依赖的内容，值是如何创建它。

You can use a closure if the configuration requires extra logic.

```php
MyServiceInterface::class => static function(ContainerInterface $container) {
    return new MyService($container->get('db'));
},
```

此外，除了 `ContainerInterface`，您还可以直接将任何已注册的服务作为闭包参数请求。注入器将自动解析并注入这些：

```php
MyServiceInterface::class => static function(ConnectionInterface $db) {
    return new MyService($db);
},
```

可以使用静态方法调用：

```php
MyServiceInterface::class => [MyFactory::class, 'create'],
```

或对象的实例：

```php
MyServiceInterface::class => new MyService(),
```

### Injecting dependencies properly

在类中直接引用容器是一个坏主意，因为代码变得不通用，耦合到容器接口，更糟糕的是，依赖变得隐藏。因此，Yii
通过根据方法参数类型在某些构造函数和方法中自动从容器注入对象来反转控制。

这主要在操作处理器的构造函数和处理方法中完成：

```php
use \Yiisoft\Cache\CacheInterface;

final readonly class MyController
{
    public function __construct(
        private CacheInterface $cache
    )
    {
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


## 参考资料

- [Martin Fowler
  的控制反转容器和依赖注入模式](https://martinfowler.com/articles/injection.html)
