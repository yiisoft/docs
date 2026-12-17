# Inyección de dependencias y contenedor

## Inyección de dependencias

Hay dos formas de reutilizar código en la programación orientada a objetos:
la herencia y la composición.

La herencia es sencilla:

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

El problema es que estas dos clases quedan acopladas o son interdependientes
sin necesidad, lo que las hace más frágiles.

Otra forma de resolverlo es la composición:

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

Aquí, `CacheInterface` es una dependencia: un contrato que nuestro objeto
necesita para funcionar. Dicho de otro modo, nuestro objeto depende del
contrato.

Passing an object that implements a contract to another object
(`CachedWidget`) is a form of dependency injection.  There are many ways to
perform it:

- Inyección por constructor. Es la mejor opción para las dependencias
  obligatorias.
- Inyección por método. Es la mejor opción para las dependencias opcionales.
- Property injection. Avoid it in PHP, except possibly for data transfer
  objects.

### Por qué usar propiedades privadas

In the composition example, the class declares the `$cache` property as
`private`.

With composition, objects interact through well-defined interfaces. Keeping
properties private prevents direct access from other objects, which makes
the code easier to maintain and helps prevent mistakes.

Esta decisión de diseño ofrece varias ventajas:

- **Encapsulation**: Private properties with getters and setters allow you
  to control access and make future changes without breaking existing code.
- **Integridad de los datos**: los setters pueden validar, normalizar o
  formatear los valores antes de guardarlos, lo que garantiza que las
  propiedades contengan datos válidos.
- **Inmutabilidad**: las propiedades privadas permiten patrones de objetos
  inmutables en los que los métodos setter `with*()` devuelven nuevas
  instancias en lugar de modificar la actual.
- **Flexibilidad**: puedes crear propiedades de solo lectura o de solo
  escritura, o añadir más adelante lógica adicional al acceso a las
  propiedades.


## Contenedor DI

To inject dependencies manually, choose a place where you can create them
without affecting your unit tests.  This is usually an action handler you
don't plan to unit test. Create the dependencies there and pass them to the
classes that need them.

Funciona bien cuando hay pocas dependencias en total y no hay dependencias
anidadas. Cuando hay muchas y cada dependencia tiene a su vez sus propias
dependencias, instanciar toda la jerarquía se convierte en un proceso
tedioso, que requiere mucho código y puede provocar errores difíciles de
depurar.

Además, muchas dependencias, como ciertos envoltorios (wrappers) de API de
terceros, son las mismas para cualquier clase que las use. Por eso tiene
sentido:

- Definir cómo instanciar esas dependencias comunes.
- Instanciarlas cuando se necesiten y solo una vez por solicitud.

Para eso sirven los contenedores de dependencias.

Un contenedor de inyección de dependencias (DI) es un objeto que sabe cómo
instanciar y configurar objetos y todos los objetos de los que estos
dependen.

Yii ofrece la funcionalidad de contenedor DI mediante los paquetes
[yiisoft/di](https://github.com/yiisoft/di) y
[yiisoft/injector](https://github.com/yiisoft/injector).

> [!NOTE]
> El contenedor solo contiene instancias compartidas. Si necesitas una factoría, usa el paquete específico
> [yiisoft/factory](https://github.com/yiisoft/factory).

> [!TIP]
> El [artículo de Martin Fowler](https://martinfowler.com/articles/injection.html) explica muy bien
> por qué es útil un contenedor DI. Aquí explicaremos principalmente cómo usar el contenedor DI que proporciona Yii.

### Configurar el contenedor

Como para crear un objeto nuevo necesitas sus dependencias, conviene
registrarlas lo antes posible. Puedes hacerlo en la configuración de la
aplicación, `config/web.php`. Para el siguiente servicio:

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

Esto equivale a lo siguiente:

```php
$myService = new MyService(42);
$myService->setDiscount(10);
```

También puedes pasar los argumentos con nombre:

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

Hay otras formas de declarar la configuración de las dependencias.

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
    // declara una clase para una interfaz y resuelve las dependencias automáticamente
    EngineInterface::class => EngineMarkOne::class,
];
```

Si tienes una dependencia con propiedades públicas, también puedes
configurarlas.


```php
final class NameProvider
{
    public string $name;
}
```

Así se hace para el ejemplo anterior:

```php
NameProvider::class => [
    'class' => NameProvider::class, 
    '$name' => 'Alex',
],
```

En este ejemplo, quizá notes que `NameProvider` se especifica dos veces. La
clave es lo que puedes solicitar como dependencia y el valor es cómo
crearla.

You can use a closure if the configuration requires extra logic.

```php
MyServiceInterface::class => static function(ContainerInterface $container) {
    return new MyService($container->get('db'));
},
```

Además de `ContainerInterface`, puedes solicitar directamente cualquier
servicio registrado como parámetro del closure. El inyector los resolverá e
inyectará automáticamente:

```php
MyServiceInterface::class => static function(ConnectionInterface $db) {
    return new MyService($db);
},
```

Se puede usar una llamada a un método estático:

```php
MyServiceInterface::class => [MyFactory::class, 'create'],
```

O una instancia de un objeto:

```php
MyServiceInterface::class => new MyService(),
```

### Inyectar dependencias correctamente

Hacer referencia directamente a un contenedor dentro de una clase es una
mala idea, ya que el código deja de ser genérico, queda acoplado a la
interfaz del contenedor y, lo que es peor, las dependencias quedan
ocultas. Por eso, Yii invierte el control inyectando automáticamente objetos
desde un contenedor en algunos constructores y métodos según los tipos de
sus argumentos.

Esto se hace principalmente en el constructor y en el método que procesa la
acción de los manejadores de acción:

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


## Referencias

- [Inversion of Control Containers and the Dependency Injection pattern, de
  Martin Fowler](https://martinfowler.com/articles/injection.html)
