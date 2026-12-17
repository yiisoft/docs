# Dizendo olá

This section describes how to create a new "Hello" page in your
application.  The page displays whatever you pass to it. If you pass
nothing, it displays `Hello!`.

Para isso, você vai definir uma rota e criar [um
handler](../structure/action.md) que faz o trabalho e monta a resposta.
Depois, vai melhorá-lo para usar uma [view](../views/view.md) na construção
da resposta.

Neste tutorial, você vai aprender três coisas:

1. Como criar um handler para responder a uma requisição.
2. Como mapear uma URL para o handler.
3. Como usar uma [view](../views/view.md) para compor o conteúdo da
   resposta.

## Criando um handler

Para a tarefa "Hello", você vai criar uma classe handler que lê o parâmetro
`message` da requisição e mostra essa mensagem de volta para o usuário. Se a
requisição não trouxer o parâmetro `message`, a action mostra a mensagem
padrão "Hello".

Crie `src/Web/Echo/Action.php`:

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

## Configurando o router

Agora, para mapear o handler para uma URL, você precisa adicionar uma rota
em `config/common/routes.php`:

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

Acima, você mapeia o padrão `/say[/{message}]` para `\App\Web\Echo\Action`.
A cada requisição, o router cria uma instância e chama o método
`__invoke()`.  A parte `{message}` do padrão grava o que for informado nessa
posição no argumento de rota `message`.  `[]` marca essa parte do padrão
como opcional.

Você também dá o nome `echo/say` a essa rota para poder gerar URLs que
apontem para ela.

## Testando

Depois de criar a action e a view, abra `http://localhost/say/Hello+World`
no navegador.

This URL displays a page with `The message is: Hello World`.

If you omit the `message` parameter in the URL, the page displays `The
message is: Hello!`.

## Criando um template de view

Normalmente, a tarefa é mais complicada do que imprimir "hello world" e
envolve renderizar algum HTML complexo. Para isso, é prático usar templates
de view. Eles são scripts que você escreve para gerar o corpo de uma
resposta.

Para a tarefa "Hello", crie um template `src/Web/Echo/template.php` que
imprime o parâmetro `message` recebido do método da action:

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

Naturalmente, você pode colocar mais conteúdo na view `say`. O conteúdo pode
ter tags HTML, texto puro e até instruções PHP. Na verdade, o serviço de
view executa a view `say` como um script PHP.

Para usar a view, você precisa alterar `src/Web/Echo/Action.php`:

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

Agora abra o navegador e confira de novo. Você deve ver um texto parecido,
mas com um layout aplicado.

Além disso, você separou a parte de como funciona da parte de como é
apresentado. Em aplicações maiores, isso ajuda muito a lidar com a
complexidade.

## Resumo

In this section, you've touched the handler and template parts of the
typical web application.  You created a handler as part of a class to handle
a specific request. You also created a view to compose the response's
content. This example didn't need a separate data source because it used
only the `message` parameter.

Você também aprendeu sobre o roteamento no Yii, que funciona como a ponte
entre as requisições do usuário e os handlers.

Na próxima seção, você vai aprender a buscar dados e adicionar uma nova
página com um formulário HTML.
