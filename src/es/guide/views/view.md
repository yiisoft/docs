# Vistas

A view presents data to users. You provide the data and a template with
placeholders and presentation logic.  The view passes the data to the
template and runs its logic. You can send the result to a browser, offer it
as a file to download, use it in an email, or present it in another form.

```mermaid
flowchart LR
  A[Data] --> V[View]
  B[Template] --> V
  V --> C[HTML]
  C --> D[Browser]
```

In Yii3 views are typically PHP files that contain presentation logic and
HTML markup. The view system provides a flexible way to organize your
presentation layer and supports features like layouts and partial
views. Instead of using plain PHP templates, you can use a template engine
such as [Twig](template-engines.md)  or
[Blade](https://github.com/lee-to/yii-blade).

## Installation

For basic view functionality, you need the `yiisoft/view` package:

```sh
composer require yiisoft/view
```

For web applications, you should also install the
`yiisoft/yii-view-renderer` package which provides
[PSR-7](https://www.php-fig.org/psr/psr-7/) compatibility and web-specific
features:

```sh
composer require yiisoft/yii-view-renderer
```

The `yiisoft/app` application template includes these packages by default.

## Basic Concepts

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

## Working with layouts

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

A typical layout file such as `src/Web/Shared/Layout/Main/layout.php` looks
like this:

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

In the template above `$applicationParams` is an array of parameters from
`config/common/application.php`.

`$aliases` refers to the [aliases component](../concept/aliases.md). The
template uses it to get the application's base URL on the server when
building URLs.

`$this` is an instance of the view that we use to get page title and output
assets. Both standard and custom.

With `$assetManager->register(MainAsset::class);` we register an asset that defines `css` to include to the page. It is
automatically copied to `public/assets` on first use. It is not very useful for a single CSS file but becomes handy as
the number of assets grows.

> [!IMPORTANT]
> Plain PHP templates don't encode output automatically. Use `Html::encode()` to prevent XSS vulnerabilities.

See the [yiisoft/view](https://github.com/yiisoft/view) documentation for
more about what you can use in a layout.

### Rendering without layout

Sometimes you need to render a view without a layout (for example, for AJAX
responses):

```php
public function ajaxContent(): ResponseInterface
{
    return $this->viewRenderer
        ->withLayout(null)
        ->render('ajax-content', ['data' => $data]);
}

// Or use the renderPartial method
public function ajaxContent(): ResponseInterface
{
    return $this->viewRenderer->renderPartial('ajax-content', ['data' => $data]);
}
```

## Nested Views and Partials

### Rendering Sub-views

You can render other views from within a view using the `$this->render()` method:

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

### Using Blocks

Blocks allow you to define content in one view and display it in another,
typically in layouts:

```php
// In a view file
<?php $this->setBlock('sidebar', $this->render('_sidebar', ['items' => $sidebarItems])) ?>

// In the layout file
<?php if ($this->hasBlock('sidebar')): ?>
    <aside><?= $this->getBlock('sidebar') ?></aside>
<?php endif ?>
```

## Rendering as String

If you need the rendered content as a string instead of a PSR-7 response:

```php
public function getEmailContent(): string
{
    return $this->viewRenderer->renderAsString('email/welcome', [
        'user' => $user,
    ]);
}
```

## View Events

The view system triggers events during the rendering process that you can
listen to:

```php
use Yiisoft\View\Event\WebView\BeforeRender;
use Yiisoft\View\Event\WebView\AfterRender;

// Example event listener
final class ViewEventListener
{
    public function onBeforeRender(BeforeRender $event): void
    {
        // Add global CSS class based on view name
        if (str_contains($event->getFile(), 'admin/')) {
            $event->getView()->registerCssClass('admin-view');
        }
    }

    public function onAfterRender(AfterRender $event): void
    {
        // Log rendering time
        $this->logger->info('View rendered', [
            'view' => $event->getFile(),
            'time' => $event->getRenderTime(),
        ]);
    }
}
```
