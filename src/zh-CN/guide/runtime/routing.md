# 路由与 URL 生成

通常，Yii 应用程序使用特定的处理器处理特定的请求。它根据请求 URL
选择处理器。应用程序中负责此工作的部分是路由器，而选择处理器、实例化并调用处理器方法的过程就是*路由*。

The reverse process of routing is *URL generation*, which creates a URL from
a given named route, route arguments, and query parameters.  When you later
request the created URL, the routing process can resolve it back into the
original route arguments and query parameters.

路由和 URL 生成是独立的服务，但它们共用同一套路由配置来进行 URL 匹配和 URL 生成。

## 配置路由

通过配置路由，您可以让应用程序识别任意 URL 格式，而无需修改现有应用代码。您可以在 `/config/routes.php`
中配置路由，文件结构如下：

```php
<?php

declare(strict_types=1);

use App\Controller\SiteController;
use Yiisoft\Router\Route;

return [
    Route::get('/')
        ->action([SiteController::class, 'index'])
        ->name('site/index')
];
```

该文件返回一个路由数组。定义路由时，您从与某种 HTTP 请求类型对应的方法开始：

- get
- post
- put
- delete
- patch
- head
- options

如果需要支持多个方法，可以使用 `methods()`：

```php
<?php

declare(strict_types=1);

use App\Controller\SiteController;
use Yiisoft\Http\Method;
use Yiisoft\Router\Route;

return [
    Route::methods([Method::GET, Method::POST], '/user/{id}')
        ->action([SiteController::class, 'user'])
        ->name('site/user')
];
```

All these methods accept a route pattern.  The route pattern defines how the
router matches the URL when routing and how it generates URL based on route
name and parameters.  You will learn about the actual syntax later in this
guide.  Specify a handler with `action()` as:

- [中间件](../structure/middleware.md) 类名。
- 处理器操作（`[HandlerClass, handlerMethod]` 数组）。
- 可调用对象。

For a handler action, Yii creates an instance of `HandlerClass` and calls
its `handlerMethod`.

```php
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Message\ResponseInterface;

final readonly class HandlerClass
{
    public function handle(ServerRequestInterface $request): ResponseInterface
    {
        // ...
    }
}
```

Yii invokes the callable directly.

```php
static function (ServerRequestInterface $request, RequestHandlerInterface $next) use ($responseFactory) {
    $response = $responseFactory->createResponse();
    $response->getBody()->write('You are at homepage.');
    return $response;
}
```

对于处理器操作和可调用对象，类型化参数会通过传递给路由的依赖注入容器自动注入。

Get current request and handler by type-hinting for `ServerRequestInterface`
and `RequestHandlerInterface`.

### Route arguments in actions

`CurrentRoute` stores named route parameters.  To pass a route parameter to
an action method parameter, use the `RouteArgument` attribute:

```php
<?php

declare(strict_types=1);

use Psr\Http\Message\ResponseInterface;
use Yiisoft\Router\HydratorAttribute\RouteArgument;
use Yiisoft\Router\Route;

return [
    Route::get('/post/{id:\d+}')
        ->action([PostController::class, 'view'])
        ->name('post/view')
];

final readonly class PostController
{
    public function view(#[RouteArgument('id')] int $id): ResponseInterface
    {
        // $id contains the value from the {id} route parameter.
    }
}
```

If a parameter has the same name as the action parameter, you can omit the
attribute name:

```php
public function view(#[RouteArgument] int $id): ResponseInterface
{
    // ...
}
```

You can also inject `CurrentRoute` into an action or a service when you need
several arguments or route metadata:

```php
<?php

declare(strict_types=1);

use Psr\Http\Message\ResponseInterface;
use Yiisoft\Router\CurrentRoute;

final readonly class PostController
{
    public function view(CurrentRoute $currentRoute): ResponseInterface
    {
        $id = $currentRoute->getArgument('id');
        $routeName = $currentRoute->getName();

        // ...
    }
}
```

Route arguments aren't request attributes.  Read them from `CurrentRoute` or
action parameters marked with `RouteArgument`.

For optional route parameters, provide a default value either in the route
with `defaults()` or in the action method signature.

You could add extra handlers to wrap primary one with `middleware()` method:

```php
<?php

declare(strict_types=1);

use Yiisoft\Http\Method;
use Yiisoft\Router\Route;

return [
    Route::methods([Method::GET], '/download/{id}')
        ->action([DownloadController::class, 'download'])
        ->name('download/id')
        ->middleware(LimitDownloadRate::class)
];
```

查阅[“中间件”](../structure/middleware.md)指南，了解更多关于如何实现中间件的内容。

在对路由进行分组时，这尤其有用：

```php
<?php

declare(strict_types=1);

use Yiisoft\Router\Group;
use Yiisoft\Router\Route;

return [
    Group::create('/api')
        ->middleware(ApiDataWrapper::class)
        ->routes(
            Route::get('/info/v2')
                ->action(ApiInfo::class)
                ->name('api/info/v2')
                ->middleware(JsonDataResponseMiddleware::class),
            Route::get('/user')
                ->action([ApiUserController::class, 'index'])
                ->name('api/user/index'),
            Route::get('/user/{login}')
                ->action([ApiUserController::class, 'profile'])
                ->middleware(JsonDataResponseMiddleware::class)
                ->name('api/user/profile'),
        )
];
```

路由器在处理任何以 `/api` 开头的 URL 之前，都会先执行 `ApiDataWrapper`。

您可以使用 `name()` 方法为路由命名。建议根据处理器的名称来选择路由名称。

您可以为路由参数设置默认值，例如：


```php
<?php

declare(strict_types=1);

use App\Controller\SiteController;
use Yiisoft\Http\Method;
use Yiisoft\Router\Route;

return [
    Route::methods([Method::GET, Method::POST], '/user[/{id}]')
        ->action([SiteController::class, 'user'])
        ->name('site/user')
        ->defaults(['id' => '42'])
];
```

此配置将同时匹配 `/user` 和 `/user/123`。两种情况下，`CurrentRoute` 服务都会填充 `id`
参数。第一种情况使用默认值 `42`，第二种情况使用 `123`。

如果 URL 只对特定主机有效，可以使用 `host()` 指定主机。

## 路由

Yii 路由非常灵活，内部可以使用不同的路由实现。实际的匹配算法可能有所不同，但基本思路是一致的。

路由器从上到下匹配配置中定义的路由。一旦匹配成功，就不再继续匹配，路由器会执行路由处理器以获取响应。如果完全没有匹配，路由器会将处理传递给[应用中间件集合](../structure/middleware.md)中的下一个中间件。

### Automatic OPTIONS responses

When the request path matches a route but the HTTP method doesn't, router
returns a `405 Method Not Allowed` response with an `Allow` header:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET
```

For an `OPTIONS` request to the same path, router returns an empty `204 No
Content` response with the same `Allow` header:

```http
HTTP/1.1 204 No Content
Allow: GET
```

The router generates this response from the configured routes before the
route action runs.  If an API endpoint needs CORS headers, attach CORS
middleware to a route group:

```php
<?php

declare(strict_types=1);

use App\Api\CorsMiddleware;
use App\Api\PostController;
use Yiisoft\Http\Method;
use Yiisoft\Router\Group;
use Yiisoft\Router\Route;

return [
    Group::create('/api')
        ->withCors(CorsMiddleware::class)
        ->routes(
            Route::methods([Method::GET, Method::POST], '/posts')
                ->action([PostController::class, 'index'])
                ->name('api/posts')
        )
];
```

## Generating URLs

要根据路由生成 URL，路由必须有名称：

```php
<?php

declare(strict_types=1);

use App\Controller\TestController;
use Yiisoft\Router\Route;

return [
    Route::get('/test')
        ->action([TestController::class, 'index'])
        ->name('test/index'),
    Route::post('/test/submit/{id}')
        ->action([TestController::class, 'submit'])
        ->name('test/submit')
];
```


生成方式如下：

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use Psr\Http\Message\ResponseInterface;
use Yiisoft\Router\UrlGeneratorInterface;

final readonly class TestController extends AbstractController
{
    protected function name(): string
    {
        return 'test';
    }

    public function index(UrlGeneratorInterface $urlGenerator): ResponseInterface
    {
        $url = $urlGenerator->generate('test/submit', ['id' => '42']);
        // ...
    }
}
```

在上述代码中，我们借助适用于操作处理器的[自动依赖注入](../concept/di-container.md)获取生成器实例。在其他服务中，可以通过类似的构造函数注入获取实例。在视图中，URL
生成器以 `$url` 变量的形式提供。

Then we use `generate()` method to get the actual URL.  It accepts a route
name, route arguments, query parameters, and a hash fragment.  The code will
return `/test/submit/42`.

The URL generator fills placeholders in the route pattern with route
arguments.  It adds any remaining arguments to the query string unless the
query parameters array already contains a parameter with the same name.

```php
$url = $urlGenerator->generate(
    'test/submit',
    ['id' => '42', 'utm' => 'newsletter'],
    ['page' => '1']
);
// $url is "/test/submit/42?page=1&utm=newsletter".
```

If you need absolute URL, use `generateAbsolute()` instead.

### Generating URL from the current route

Use `generateFromCurrent()` to change specific values in the current URL.
The first argument replaces route arguments, and the second adds or replaces
query parameters.  The method keeps all other route arguments and query
parameters.

For example, you can link to the next page while keeping the current filters
and sort order.

If `page` is a query parameter, pass it in the second argument.

```php
// Current URL: /articles?tag=yii&sort=created_at&page=1
$url = $urlGenerator->generateFromCurrent([], ['page' => '2']);
// /articles?tag=yii&sort=created_at&page=2
```

If the route pattern is `/articles/page/{page:\d+}`, pass `page` in the
first argument.

```php
// Current URL: /articles/page/1?tag=yii&sort=created_at
$url = $urlGenerator->generateFromCurrent(['page' => '2']);
// /articles/page/2?tag=yii&sort=created_at
```

If both URL formats serve the same content, choose one as canonical.

### Locale-based URLs

When the locale is part of the URL path, define it as a route argument.  For
a Yii application with routes in `config/common/routes.php`, wrap localized
routes in a group with a locale parameter:

```php
<?php

declare(strict_types=1);

use App\Web\HomePage\Action as HomePageAction;
use App\Web\Post\ViewAction as PostViewAction;
use Yiisoft\Router\Group;
use Yiisoft\Router\Route;

return [
    Group::create('/{_locale:en-US|de}')
        ->routes(
            Route::get('/')
                ->action(HomePageAction::class)
                ->name('home'),
            Route::get('/posts/{slug}')
                ->action(PostViewAction::class)
                ->name('post/view')
        )
];
```

The route `/de/posts/welcome` matches the `post/view` route and stores
`_locale` as a route argument with the `de` value.

In middleware that chooses the request locale, read this argument from
`CurrentRoute`:

```php
<?php

declare(strict_types=1);

namespace App\Web\Middleware;

use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\MiddlewareInterface;
use Psr\Http\Server\RequestHandlerInterface;
use Yiisoft\Router\CurrentRoute;
use Yiisoft\Router\UrlGeneratorInterface;
use Yiisoft\Translator\TranslatorInterface;
use Yiisoft\View\WebView;

final readonly class LocaleMiddleware implements MiddlewareInterface
{
    private const DEFAULT_LOCALE = 'en-US';

    public function __construct(
        private CurrentRoute $currentRoute,
        private TranslatorInterface $translator,
        private UrlGeneratorInterface $urlGenerator,
        private WebView $view,
    ) {}

    public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface
    {
        $locale = $this->currentRoute->getArgument('_locale', self::DEFAULT_LOCALE);

        $this->translator->setLocale($locale);
        $this->view->setLocale($locale);
        $this->urlGenerator->setDefaultArgument('_locale', $locale);

        return $handler->handle($request);
    }
}
```

Register this middleware in the localized route group before the route
action:

```php
use App\Web\HomePage\Action as HomePageAction;
use App\Web\Middleware\LocaleMiddleware;
use Yiisoft\Router\Group;
use Yiisoft\Router\Route;

return [
    Group::create('/{_locale:en-US|de}')
        ->middleware(LocaleMiddleware::class)
        ->routes(
            Route::get('/')
                ->action(HomePageAction::class)
                ->name('home')
        )
];
```

After the middleware sets the default `_locale` argument, URL generation can
omit it:

```php
$url = $urlGenerator->generate('post/view', ['slug' => 'welcome']);
// On a German page, $url is "/de/posts/welcome".
```

For a language switcher, use `generateFromCurrent()` and replace only the
locale argument:

```php
$url = $urlGenerator->generateFromCurrent(
    ['_locale' => 'en-US'],
    fallbackRouteName: 'home'
);
```

## Route patterns

所使用的路由模式取决于底层实现。默认实现为 [nikic/FastRoute](https://github.com/nikic/FastRoute)。

基本模式是静态的，如 `/test`，这意味着必须完全匹配才能成功路由。

### Named Parameters

A pattern can include one or more named parameters in the form
`{ParamName:RegExp}`.  Here, `ParamName` is the parameter name and `RegExp`
is an optional regular expression that matches parameter values.  If you
omit `RegExp`, the value should be a string without a slash.

> [!NOTE]
> You can only use regular expressions inside parameters. The router treats the rest of the pattern as plain text.

不能使用捕获组。例如 `{lang:(en|de)}` 不是有效的占位符，因为 `()` 是捕获组。应改用 `{lang:en|de}` 或
`{lang:(?:en|de)}`。

On a route match router fills `CurrentRoute` arguments with values matching
the corresponding parts of the URL.  When you use the rule to create a URL,
it inserts each parameter value where the corresponding parameter appears in
the pattern.

让我们通过示例来说明命名参数的工作方式。假设您声明了以下三个模式：


1. `'posts/{year:\d{4}}/{category}`
2. `'posts'`
3. `'post/{id:\d+}'`

- `/posts` 匹配第二个模式；
- `/posts/2014/php` 匹配第一个模式，参数 `year` 的值为 2014，`category` 的值为 `php`；
- `/post/100` 匹配第三个模式，`id` 参数值为 100；
- `/posts/php` 不匹配任何模式。

生成 URL 时，应使用以下参数：

```php
echo $url->generate('first', ['year' => '2020', 'category' => 'Virology']);
echo $url->generate('second');
echo $url->generate('third', ['id' => '42']);
```

### Optional parts

可选模式部分应用 `[` 和 `]` 包裹。例如，`/posts[/{id}]` 模式可以同时匹配 `http://example.com/posts`
和 `http://example.com/posts/42`。路由器只在第二种情况下填充 `CurrentRoute` 服务的 `id`
参数。此时可以指定默认值：

```php
use \Yiisoft\Router\Route;

Route::get('/posts[/{id}]')->defaults(['id' => '1']);
```

可选部分只支持在路由末尾，不支持在路由中间。

### Variable number of path segments <span id="variable-path-segments"></span>

Use nested trailing optional parts when you know the maximum number of path
segments.  For example, the following route accepts up to two segments after
`/docs`.

```php
<?php

declare(strict_types=1);

use App\Web\Docs\PageAction;
use Yiisoft\Router\Route;

return [
    Route::get('/docs[/{section}[/{page}]]')
        ->action(PageAction::class)
        ->name('docs/page'),
];
```

This route matches `/docs`, `/docs/guide`, and `/docs/guide/routing`.  To
generate these paths, pass `section` whenever you pass `page`.

```php
echo $urlGenerator->generate('docs/page');
// "/docs"

echo $urlGenerator->generate('docs/page', ['section' => 'guide']);
// "/docs/guide"

echo $urlGenerator->generate('docs/page', [
    'section' => 'guide',
    'page' => 'routing',
]);
// "/docs/guide/routing"
```

To match one or more segments, use a regular expression that matches
slashes.

```php
<?php

declare(strict_types=1);

use App\Web\File\ViewAction;
use Yiisoft\Router\Route;

return [
    Route::get('/files/{path:.+}')
        ->action(ViewAction::class)
        ->name('files/path'),
];
```

This route matches `/files/2026/report.pdf` and captures `2026/report.pdf`
as a single `path` argument.  When you pass that value to `generate()`, the
generator encodes the slash as `%2F`.

```php
echo $urlGenerator->generate('files/path', ['path' => '2026/report.pdf']);
// "/files/2026%2Freport.pdf"
```

To keep `/` as a separator in generated paths, use a separate argument for
each segment.  You can use nested optional parts or define a route for each
path structure.
