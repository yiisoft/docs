# Views

A view presents data to users. You provide the data and a template with
placeholders and presentation logic.  The view passes the data to the
template and runs its logic. You can send the result to a browser, offer it
as a file to download, use it in an email, or present it in another form.

```mermaid
flowchart LR
  A[Dados] --> V[View]
  B[Template] --> V
  V --> C[HTML]
  C --> D[Navegador]
```

In Yii3 views are typically PHP files that contain presentation logic and
HTML markup. The view system provides a flexible way to organize your
presentation layer and supports features like layouts and partial
views. Instead of using plain PHP templates, you can use a template engine
such as [Twig](template-engines.md)  or
[Blade](https://github.com/lee-to/yii-blade).

## Instalação

Para a funcionalidade básica de views, você precisa do pacote
`yiisoft/view`:

```sh
composer require yiisoft/view
```

Em aplicações web, instale também o pacote `yiisoft/yii-view-renderer`, que
oferece compatibilidade com [PSR-7](https://www.php-fig.org/psr/psr-7/) e
recursos específicos para a web:

```sh
composer require yiisoft/yii-view-renderer
```

The `yiisoft/app` application template includes these packages by default.

## Conceitos básicos

A view template file contains presentation logic.  In the `yiisoft/app`
template, view files are typically stored alongside their controllers (for
example, `src/Web/Echo/Action.php`). Here's a simple view file example,
`src/Web/Echo/template.php`:

```php
<?php
use Yiisoft\Html\Html;
/* @var string $message */
?>

<p>The message is: <?= Html::encode($message) ?></p>
```

Here, `$message` is part of the data you pass to the template when you
render it with `WebViewRenderer`.  For example, consider
`src/Web/Echo/Action.php`.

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

The first argument of `render()` is the path to the template file. In
`yiisoft/app`, template files typically reside alongside their actions. We
return the result immediately because it is ready to send to the browser.

## Trabalhando com layouts

Most web applications use a common layout for all pages. In the
`yiisoft/app` template, you can find layouts in
`src/Web/Shared/Layout/Main/`. You can set a default layout in
`config/common/params.php`.

```php
return [
    'yiisoft/yii-view-renderer' => [
        'viewPath' => null,
        'layout' => '@src/Web/Shared/Layout/Main/layout.php',
    ],
];
```

Um arquivo de layout típico, como `src/Web/Shared/Layout/Main/layout.php`,
tem esta cara:

```php
<?php

declare(strict_types=1);

use App\Web\Shared\Layout\Main\MainAsset;
use Yiisoft\Html\Html;

/**
 * @var \App\Shared\ApplicationParams $applicationParams
 * @var Yiisoft\Aliases\Aliases $aliases
 * @var Yiisoft\Assets\AssetManager $assetManager
 * @var string $content
 * @var string|null $csrf
 * @var Yiisoft\View\WebView $this
 * @var Yiisoft\Router\CurrentRoute $currentRoute
 * @var Yiisoft\Router\UrlGeneratorInterface $urlGenerator
 */

$assetManager->register(MainAsset::class);

$this->addCssFiles($assetManager->getCssFiles());
$this->addCssStrings($assetManager->getCssStrings());
$this->addJsFiles($assetManager->getJsFiles());
$this->addJsStrings($assetManager->getJsStrings());
$this->addJsVars($assetManager->getJsVars());

$this->beginPage()
?>
<!DOCTYPE html>
<html lang="<?= Html::encode($applicationParams->locale) ?>">
<head>
    <meta charset="<?= Html::encode($applicationParams->charset) ?>">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="icon" href="<?= $aliases->get('@baseUrl/favicon.svg') ?>" type="image/svg+xml">
    <title><?= Html::encode($this->getTitle()) ?></title>
    <?php $this->head() ?>
</head>
<body>
<?php $this->beginBody() ?>

<div class="header">
    <a href="/">
        <?= Html::encode($applicationParams->name) ?>
    </a>
</div>

<div class="content">    
    <?= $content ?>
</div>

<div class="footer">
    © <?= date('Y') ?>  <?= Html::encode($applicationParams->name) ?>    
</div>

<?php $this->endBody() ?>
</body>
</html>
<?php $this->endPage() ?>
```

No template acima, `$applicationParams` é um array de parâmetros de
`config/common/application.php`.

`$aliases` refers to the [aliases component](../concept/aliases.md). The
template uses it to get the application's base URL on the server when
building URLs.

`$this` é uma instância da view que usamos para obter o título da página e
gerar a saída dos assets, tanto os padrão quanto os personalizados.

Com `$assetManager->register(MainAsset::class);` registramos um asset que define o `css` a ser incluído na página. Ele é
copiado automaticamente para `public/assets` no primeiro uso. Isso não ajuda muito com um único arquivo CSS, mas se torna útil
conforme o número de assets cresce.

> [!IMPORTANT]
> Plain PHP templates don't encode output automatically. Use `Html::encode()` to prevent XSS vulnerabilities.

See the [yiisoft/view](https://github.com/yiisoft/view) documentation for
more about what you can use in a layout.

### Renderizando sem layout

Às vezes você precisa renderizar uma view sem layout (por exemplo, para
respostas AJAX):

```php
public function ajaxContent(): ResponseInterface
{
    return $this->viewRenderer
        ->withLayout(null)
        ->render('ajax-content', ['data' => $data]);
}

// Ou use o método renderPartial
public function ajaxContent(): ResponseInterface
{
    return $this->viewRenderer->renderPartial('ajax-content', ['data' => $data]);
}
```

## Views aninhadas e parciais

### Renderizando sub-views

Você pode renderizar outras views de dentro de uma view com o método `$this->render()`:

```php
<?php

declare(strict_types=1);

/**
 * @var \Yiisoft\View\WebView $this
 * @var \App\Entity\Post[] $posts
 */
?>
<div class="posts">
    <?php foreach ($posts as $post): ?>
        <?= $this->render('_post_item', ['post' => $post]) ?>
    <?php endforeach; ?>
</div>
```

**src/Web/Post/_item.php**
```php
<?php

declare(strict_types=1);

use Yiisoft\Html\Html;

/**
 * @var \Yiisoft\View\WebView $this
 * @var \App\Entity\Post $post
 */
?>
<article class="post">
    <h2><?= Html::encode($post->getTitle()) ?></h2>
    <p><?= Html::encode($post->getExcerpt()) ?></p>
    <time><?= $post->getCreatedAt()->format('Y-m-d') ?></time>
</article>
```

### Usando blocos

Os blocos permitem definir conteúdo em uma view e exibi-lo em outra,
normalmente nos layouts:

```php
// Em um arquivo de view
<?php $this->setBlock('sidebar', $this->render('_sidebar', ['items' => $sidebarItems])) ?>

// No arquivo de layout
<?php if ($this->hasBlock('sidebar')): ?>
    <aside><?= $this->getBlock('sidebar') ?></aside>
<?php endif ?>
```

## Renderizando como string

Se você precisa do conteúdo renderizado como string em vez de uma resposta
PSR-7:

```php
public function getEmailContent(): string
{
    return $this->viewRenderer->renderAsString('email/welcome', [
        'user' => $user,
    ]);
}
```

## Eventos de view

O sistema de views dispara eventos durante a renderização, e você pode
escutá-los:

```php
use Yiisoft\View\Event\WebView\BeforeRender;
use Yiisoft\View\Event\WebView\AfterRender;

// Exemplo de listener de eventos
final class ViewEventListener
{
    public function onBeforeRender(BeforeRender $event): void
    {
        // Adiciona uma classe CSS global com base no nome da view
        if (str_contains($event->getFile(), 'admin/')) {
            $event->getView()->registerCssClass('admin-view');
        }
    }

    public function onAfterRender(AfterRender $event): void
    {
        // Registra no log o tempo de renderização
        $this->logger->info('View rendered', [
            'view' => $event->getFile(),
            'time' => $event->getRenderTime(),
        ]);
    }
}
```
