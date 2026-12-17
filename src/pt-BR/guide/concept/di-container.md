# Injeção de dependência e container

## Injeção de dependência

Há duas formas de reaproveitar código em POO: herança e composição.

A herança é simples:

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

O problema aqui é que essas duas classes ficam acopladas ou interdependentes
sem necessidade, o que as torna mais frágeis.

Outra forma de resolver isso é a composição:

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

Aqui, `CacheInterface` é uma dependência: um contrato de que o nosso objeto
precisa para funcionar. Em outras palavras, o nosso objeto depende do
contrato.

Passing an object that implements a contract to another object
(`CachedWidget`) is a form of dependency injection.  There are many ways to
perform it:

- Injeção pelo construtor. A melhor para dependências obrigatórias.
- Injeção por método. A melhor para dependências opcionais.
- Property injection. Avoid it in PHP, except possibly for data transfer
  objects.

### Por que usar propriedades privadas

In the composition example, the class declares the `$cache` property as
`private`.

With composition, objects interact through well-defined interfaces. Keeping
properties private prevents direct access from other objects, which makes
the code easier to maintain and helps prevent mistakes.

Essa escolha de design traz vários benefícios:

- **Encapsulation**: Private properties with getters and setters allow you
  to control access and make future changes without breaking existing code.
- **Integridade dos dados**: setters podem validar, normalizar ou formatar
  valores antes de armazená-los, garantindo que as propriedades contenham
  dados válidos.
- **Imutabilidade**: propriedades privadas permitem padrões de objetos
  imutáveis, em que os métodos `with*()` retornam novas instâncias em vez de
  modificar a atual.
- **Flexibilidade**: você pode criar propriedades somente leitura ou somente
  escrita, ou acrescentar lógica ao acesso às propriedades mais tarde.


## Container de DI

To inject dependencies manually, choose a place where you can create them
without affecting your unit tests.  This is usually an action handler you
don't plan to unit test. Create the dependencies there and pass them to the
classes that need them.

Isso funciona bem quando há poucas dependências no total e quando não há
dependências aninhadas. Quando há muitas e cada dependência tem as suas
próprias dependências, instanciar a hierarquia inteira se torna um processo
tedioso, que exige muito código e pode levar a erros difíceis de depurar.

Além disso, muitas dependências, como certos wrappers de APIs de terceiros,
são as mesmas para qualquer classe que as use.  Então faz sentido:

- Definir como instanciar essas dependências comuns.
- Instanciá-las quando necessário e apenas uma vez por requisição.

É para isso que servem os containers de dependências.

Um container de injeção de dependência (DI) é um objeto que sabe como
instanciar e configurar objetos e todos os objetos dos quais eles dependem.

O Yii fornece o container de DI por meio dos pacotes
[yiisoft/di](https://github.com/yiisoft/di) e
[yiisoft/injector](https://github.com/yiisoft/injector).

> [!NOTE]
> O container contém apenas instâncias compartilhadas. Se você precisar de uma factory, use o pacote dedicado
> [yiisoft/factory](https://github.com/yiisoft/factory).

> [!TIP]
> O [artigo de Martin Fowler](https://martinfowler.com/articles/injection.html) explica bem
> por que um container de DI é útil. Aqui vamos explicar principalmente o uso do container de DI fornecido pelo Yii.

### Configurando o container

Como para criar um novo objeto você precisa das dependências dele,
registre-as o quanto antes.  Você pode fazer isso na configuração da
aplicação, `config/web.php`. Para o seguinte serviço:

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

Isso equivale ao seguinte:

```php
$myService = new MyService(42);
$myService->setDiscount(10);
```

Você também pode passar argumentos com nomes:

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

Há outras formas de declarar a configuração de dependências.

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
    // declara uma classe para uma interface, resolvendo as dependências automaticamente
    EngineInterface::class => EngineMarkOne::class,
];
```

Se você tiver uma dependência com propriedades públicas, também pode
configurá-la.


```php
final class NameProvider
{
    public string $name;
}
```

Veja como fazer isso no exemplo acima:

```php
NameProvider::class => [
    'class' => NameProvider::class, 
    '$name' => 'Alex',
],
```

Neste exemplo, você pode notar que `NameProvider` aparece duas vezes. A
chave é o que você pode solicitar como dependência, e o valor é como
criá-la.

You can use a closure if the configuration requires extra logic.

```php
MyServiceInterface::class => static function(ContainerInterface $container) {
    return new MyService($container->get('db'));
},
```

Além do `ContainerInterface`, você pode solicitar qualquer serviço
registrado diretamente como parâmetro da closure.  O injector vai
resolvê-los e injetá-los automaticamente:

```php
MyServiceInterface::class => static function(ConnectionInterface $db) {
    return new MyService($db);
},
```

É possível usar a chamada de um método estático:

```php
MyServiceInterface::class => [MyFactory::class, 'create'],
```

Ou uma instância de um objeto:

```php
MyServiceInterface::class => new MyService(),
```

### Injetando dependências corretamente

Referenciar o container diretamente em uma classe é uma má ideia, porque o
código deixa de ser genérico, fica acoplado à interface do container e, pior
ainda, as dependências ficam escondidas.  Por isso, o Yii inverte o
controle, injetando automaticamente objetos do container em alguns
construtores e métodos com base nos tipos dos argumentos.

Isso é feito principalmente no construtor e no método de tratamento dos
handlers de action:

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


## Referências

- [Inversion of Control Containers and the Dependency Injection pattern, de
  Martin Fowler](https://martinfowler.com/articles/injection.html)
