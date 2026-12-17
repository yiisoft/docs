# Decir hola

This section describes how to create a new "Hello" page in your
application.  The page displays whatever you pass to it. If you pass
nothing, it displays `Hello!`.

Para conseguirlo, definirás una ruta y crearás [un
manejador](../structure/action.md) que haga el trabajo y construya la
respuesta. Después lo mejorarás para que use una [vista](../views/view.md)
al construir la respuesta.

Con este tutorial aprenderás tres cosas:

1. Cómo crear un manejador que responda a una solicitud.
2. Cómo asociar una URL al manejador.
3. Cómo usar una [vista](../views/view.md) para componer el contenido de la
   respuesta.

## Crear un manejador

Para la tarea "Hello", crearás una clase manejadora que lee un parámetro
`message` de la solicitud y muestra ese mensaje al usuario. Si la solicitud
no proporciona un parámetro `message`, la acción mostrará el mensaje
predeterminado "Hello".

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

## Configurar el router

Ahora, para asociar tu manejador a una URL, tienes que añadir una ruta en
`config/common/routes.php`:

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

En el código anterior, asocias el patrón `/say[/{message}]` a
`\App\Web\Echo\Action`. Para cada solicitud, el router crea una instancia y
llama al método `__invoke()`. La parte `{message}` del patrón guarda en el
argumento de ruta `message` lo que se indique en esa posición. `[]` marca
esa parte del patrón como opcional.

También le das el nombre `echo/say` a esta ruta para poder generar URL que
apunten a ella.

## Probarlo

Después de crear la acción y la vista, abre
`http://localhost/say/Hello+World` en tu navegador.

This URL displays a page with `The message is: Hello World`.

If you omit the `message` parameter in the URL, the page displays `The
message is: Hello!`.

## Crear una plantilla de vista

Normalmente, la tarea es más complicada que imprimir "hello world" e implica
renderizar un HTML complejo. Para eso resulta práctico usar plantillas de
vista: son scripts que escribes para generar el cuerpo de una respuesta.

Para la tarea "Hello", crea una plantilla `src/Web/Echo/template.php` que
imprima el parámetro `message` recibido del método de acción:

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

Naturalmente, puedes poner más contenido en la vista `say`. El contenido
puede incluir etiquetas HTML, texto plano e incluso sentencias PHP. De
hecho, el servicio de vistas ejecuta la vista `say` como un script PHP.

Para usar la vista, tienes que cambiar `src/Web/Echo/Action.php`:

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

Ahora abre el navegador y compruébalo de nuevo. Deberías ver un texto
parecido, pero con un layout aplicado.

Además, has separado la parte que define cómo funciona de la parte que
define cómo se presenta. En aplicaciones más grandes, esto ayuda mucho a
gestionar la complejidad.

## Resumen

In this section, you've touched the handler and template parts of the
typical web application.  You created a handler as part of a class to handle
a specific request. You also created a view to compose the response's
content. This example didn't need a separate data source because it used
only the `message` parameter.

También has aprendido cómo funciona el enrutamiento en Yii, que actúa como
puente entre las solicitudes de los usuarios y los manejadores.

En la siguiente sección aprenderás a obtener datos y a añadir una página
nueva que contiene un formulario HTML.
