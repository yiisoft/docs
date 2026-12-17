# Dire ciao

This section describes how to create a new "Hello" page in your
application.  The page displays whatever you pass to it. If you pass
nothing, it displays `Hello!`.

Per raggiungere questo obiettivo, definirai una rotta e creerai [un gestore
di richieste](../structure/action.md) che esegue il lavoro e forma la
risposta. Poi lo migliorerai per usare [una vista](../views/view.md) per
costruire la risposta.

Attraverso questo tutorial, imparerai tre cose:

1. Come creare un gestore di richieste per rispondere a una richiesta.
2. Come mappare l'URL al gestore di richieste.
3. Come usare [una vista](../views/view.md) per comporre il contenuto della
   risposta.

## Creating a handler

Per il compito "Hello", creerai una classe gestore di richieste che legge un
parametro `message` dalla richiesta e visualizza quel messaggio
all'utente. Se la richiesta non fornisce un parametro `message`, l'azione
visualizzerà il messaggio "Hello" predefinito.

Crea `src/Web/Echo/Action.php`:

```php
<?php

declare(strict_types=1);

namespace App\Web\Echo;

use Psr\Http\Message\ResponseFactoryInterface;
use Psr\Http\Message\ResponseInterface;
use Yiisoft\Html\Html;
use Yiisoft\Router\HydratorAttribute\RouteArgument;

final readonly class Action
{
    public function __construct(
        private ResponseFactoryInterface $responseFactory,
    ) {}

    public function __invoke(
        #[RouteArgument('message')]
        string $message = 'Hello!'
    ): ResponseInterface
    {
        $response = $this->responseFactory->createResponse();
        $response->getBody()->write('The message is: ' . Html::encode($message));
        return $response;
    }
}
```

In this example, the `RouteArgument` attribute supplies the message from the
URL to the `$message` parameter of `__invoke`. The default value is
`"Hello!"`. When you request `/say/Goodbye`, the action assigns "Goodbye" to
`$message`.

The application passes the response through the [middleware
stack](../structure/middleware.md) to the emitter that sends the response to
the user.

## Configurazione del router

Ora, per mappare il tuo gestore di richieste all'URL, devi aggiungere una
rotta in `config/common/routes.php`:

```php
<?php

declare(strict_types=1);

use App\Web;
use Yiisoft\Router\Group;
use Yiisoft\Router\Route;

return [
    Group::create()
        ->routes(
            Route::get('/')
                ->action(Web\HomePage\Action::class)
                ->name('home'),
            Route::get('/say[/{message}]')
                ->action(Web\Echo\Action::class)
                ->name('echo/say'),
        ),
];
```

In the above, you map the `/say[/{message}]` pattern to
`\App\Web\Echo\Action`.  For a request, the router creates an instance and
calls the `__invoke()` method.  The `{message}` part of the pattern writes
anything specified in this place to the `message` route argument.  `[]`
marks this part of the pattern as optional.

Dai anche un nome `echo/say` a questa rotta per poter generare URL che
puntano ad essa.

## Trying it out

Dopo aver creato l'azione e la vista apri `http://localhost/say/Hello+World`
nel tuo browser.

This URL displays a page with `The message is: Hello World`.

If you omit the `message` parameter in the URL, the page displays `The
message is: Hello!`.

## Creating a View Template

Solitamente, il compito è più complicato che stampare "hello world" e
comporta il rendering di HTML complesso. Per questo compito, è utile usare
modelli di vista. Sono script che scrivi per generare il corpo della
risposta.

Per il compito "Hello", crea un modello `src/Web/Echo/template.php` che
stampa il parametro `message` ricevuto dal metodo dell'azione:

```php
<?php
use Yiisoft\Html\Html;
/* @var string $message */
?>

<p>The message is: <?= Html::encode($message) ?></p>
```

The template HTML-encodes the `message` parameter before printing it. A user
could embed malicious JavaScript in this parameter. Encoding it helps
prevent [cross-site scripting (XSS)
attacks](https://en.wikipedia.org/wiki/Cross-site_scripting).

Naturalmente, puoi inserire più contenuto nella vista `say`. Il contenuto
può consistere di tag HTML, testo semplice e persino istruzioni
PHP. Infatti, il servizio di vista esegue la vista `say` come uno script
PHP.

Per usare la vista, devi modificare `src/Web/Echo/Action.php`:

```php
<?php

declare(strict_types=1);

namespace App\Web\Echo;

use Psr\Http\Message\ResponseInterface;
use Yiisoft\Router\HydratorAttribute\RouteArgument;
use Yiisoft\Yii\View\Renderer\WebViewRenderer;

final readonly class Action
{
    public function __construct(
        private WebViewRenderer $viewRenderer,
    ) {}

    public function __invoke(
        #[RouteArgument('message')]
        string $message = 'Hello!'
    ): ResponseInterface
    {
        return $this->viewRenderer->render(__DIR__ . '/template', [
            'message' => $message,
        ]);
    }
}
```

Ora apri il tuo browser e controllalo di nuovo. Dovresti vedere il testo
simile ma con un layout applicato.

Inoltre, hai separato la parte su come funziona e la parte su come viene
presentata. Nelle applicazioni più grandi, questo aiuta molto a gestire la
complessità.

## Summary

In this section, you've touched the handler and template parts of the
typical web application.  You created a handler as part of a class to handle
a specific request. You also created a view to compose the response's
content. This example didn't need a separate data source because it used
only the `message` parameter.

Hai anche imparato sul routing in Yii, che funge da ponte tra le richieste
utente e i gestori di richieste.

Nella prossima sezione, imparerai come recuperare dati e aggiungere una
nuova pagina contenente un modulo HTML.
