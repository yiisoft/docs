# 视图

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

## 安装

对于基本的视图功能，您需要 `yiisoft/view` 包：

```sh
composer require yiisoft/view
```

对于 Web 应用程序，您还应该安装 `yiisoft/yii-view-renderer` 包，它提供
[PSR-7](https://www.php-fig.org/psr/psr-7/) 兼容性和 Web 特定功能：

```sh
composer require yiisoft/yii-view-renderer
```

The `yiisoft/app` application template includes these packages by default.

## 基本概念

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

## 使用布局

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

典型的布局文件，例如 `src/Web/Shared/Layout/Main/layout.php`，如下所示：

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

在上面的模板中，`$applicationParams` 是来自 `config/common/application.php` 的参数数组。

`$aliases` refers to the [aliases component](../concept/aliases.md). The
template uses it to get the application's base URL on the server when
building URLs.

`$this` 是视图的实例，我们用它来获取页面标题和输出资源，包括标准的和自定义的。

使用 `$assetManager->register(MainAsset::class);` 我们注册一个资源，定义要包含在页面中的 `css`。它在
首次使用时会自动复制到 `public/assets`。对于单个 CSS 文件来说用处不大，但随着
资源数量的增加，它会变得很方便。

> [!IMPORTANT]
> Plain PHP templates don't encode output automatically. Use `Html::encode()` to prevent XSS vulnerabilities.

See the [yiisoft/view](https://github.com/yiisoft/view) documentation for
more about what you can use in a layout.

### 不使用布局渲染

有时您需要渲染没有布局的视图（例如，对于 AJAX 响应）：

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

## 嵌套视图和局部视图

### 渲染子视图

您可以使用 `$this->render()` 方法从视图中渲染其他视图：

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

### 使用块

块允许您在一个视图中定义内容，并在另一个视图（通常是布局）中显示它：

```php
// In a view file
<?php $this->setBlock('sidebar', $this->render('_sidebar', ['items' => $sidebarItems])) ?>

// In the layout file
<?php if ($this->hasBlock('sidebar')): ?>
    <aside><?= $this->getBlock('sidebar') ?></aside>
<?php endif ?>
```

## 渲染为字符串

如果您需要将渲染内容作为字符串而不是 PSR-7 响应：

```php
public function getEmailContent(): string
{
    return $this->viewRenderer->renderAsString('email/welcome', [
        'user' => $user,
    ]);
}
```

## 视图事件

视图系统在渲染过程中触发您可以监听的事件：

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
