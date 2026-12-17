# Eventos

Events allow you to run custom code at certain execution points without
changing the code that emits the event.  You attach custom code called a
listener to an event. When you dispatch the event, the dispatcher calls the
listener.

Por exemplo, quando um usuário se cadastra, você precisa enviar um e-mail de
boas-vindas. Dá para fazer isso no `SignupService`.  Mais tarde, quando você
também precisar redimensionar a imagem de avatar do usuário, o serviço vai
ter que saber disso também.

A cleaner flow is to dispatch a `UserSignedUp` event from
`SignupService`. The welcome email sender and the avatar processor listen to
this event. To handle more work during signup, register another listener.

O Yii usa o [yiisoft/yii-event](https://github.com/yiisoft/yii-event) para a
configuração de eventos da aplicação. Ele é construído sobre o pacote
[yiisoft/event-dispatcher](https://github.com/yiisoft/event-dispatcher), que
fornece um event dispatcher compatível com
[PSR-14](https://www.php-fig.org/psr/psr-14/).

## Classes de evento

Um evento é um objeto. Normalmente ele contém os dados de que os listeners
precisam:

```php
final readonly class UserSignedUp
{
    public function __construct(
        public SignupForm $form,
    ) {}
}
```

## Listeners de eventos

Um listener de evento é um [callable do
PHP](https://www.php.net/manual/en/language.types.callable.php) que recebe
um evento:

```php
static function (UserSignedUp $event): void {
    // Envia um e-mail de boas-vindas.
}
```

Você também pode usar uma classe invocável:

```php
final readonly class WelcomeEmailSender
{
    public function __invoke(UserSignedUp $event): void
    {
        // Envia um e-mail de boas-vindas.
    }
}
```

## Configurando listeners de eventos

Em uma aplicação, configure os listeners em:

- `config/events.php` para todos os tipos de aplicação.
- `config/events-web.php` para eventos da aplicação web.
- `config/events-console.php` para eventos da aplicação de console.

A configuração é um array em que as chaves são os nomes das classes de
evento e os valores são listas de listeners:

```php
<?php

declare(strict_types=1);

use App\Event\UserSignedUp;
use App\EventListener\WelcomeEmailSender;
use App\Service\AvatarProcessor;

return [
    UserSignedUp::class => [
        WelcomeEmailSender::class,
        static fn (UserSignedUp $event, AvatarProcessor $avatarProcessor) => $avatarProcessor->resize($event->form),
    ],
];
```

The listener may be a closure, a callable array, an invokable object, an
invokable class name, or a DI alias.

Yii resolves listener dependencies at dispatch time.  For closures and
callable arrays, Yii passes the event as the first argument.  The injector
resolves the remaining parameters using the DI container.  For invokable
class names, the container provides an instance of the class.

## Disparando eventos

Para disparar um evento, use `Psr\EventDispatcher\EventDispatcherInterface`:

```php
use Psr\EventDispatcher\EventDispatcherInterface;

final readonly class SignupService
{
    public function __construct(
        private EventDispatcherInterface $eventDispatcher,
    ) {}

    public function signup(SignupForm $form): void
    {
        // Cadastra o usuário.

        $this->eventDispatcher->dispatch(new UserSignedUp($form));
    }
}
```

O dispatcher pede a um listener provider os listeners que correspondem ao
evento e os chama um por um.

## Ordem dos listeners

If you configure several listeners for one event, the dispatcher calls them
in configuration order.  If an event implements
`Psr\EventDispatcher\StoppableEventInterface`, the dispatcher checks
`isPropagationStopped()` before calling the next listener. When it returns
`true`, the dispatcher stops processing the event.

Mantenha os listeners independentes sempre que possível. A ordem é útil para
necessidades técnicas, mas a lógica de negócio costuma ser mais fácil de
manter quando cada listener consegue rodar sozinho.

## Hierarquia de eventos

Events don't have names or wildcard matching. To handle several related
events with one listener, use event class names, interfaces, and
inheritance.

```php
interface DocumentEvent
{
}

final readonly class BeforeDocumentProcessed implements DocumentEvent
{
}

final readonly class AfterDocumentProcessed implements DocumentEvent
{
}
```

Com a interface, você pode escutar todos os eventos relacionados a
documentos:

```php
use Yiisoft\EventDispatcher\Provider\ListenerCollection;
use Yiisoft\EventDispatcher\Provider\Provider;

$listeners = (new ListenerCollection())
    ->add(static function (DocumentEvent $event): void {
        // Registra em log os eventos de documentos.
    });

$provider = new Provider($listeners);
```

## Configuração manual do listener provider

Em uma aplicação, use a configuração de eventos. Para código de pacotes ou
testes, você pode criar um listener provider manualmente:

```php
use Yiisoft\EventDispatcher\Dispatcher\Dispatcher;
use Yiisoft\EventDispatcher\Provider\ListenerCollection;
use Yiisoft\EventDispatcher\Provider\Provider;

$listeners = (new ListenerCollection())
    ->add(static function (UserSignedUp $event): void {
        // Envia um e-mail de boas-vindas.
    });

$provider = new Provider($listeners);
$dispatcher = new Dispatcher($provider);

$dispatcher->dispatch(new UserSignedUp($form));
```

`ListenerCollection::add()` retorna uma nova instância da coleção. Atribua o resultado ao montar uma coleção passo a passo:

```php
$listeners = new ListenerCollection();
$listeners = $listeners->add(
    static function (UserSignedUp $event): void {
        // Envia um e-mail de boas-vindas.
    },
    UserSignedUp::class,
);
```
