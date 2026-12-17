# Говорим «Привет»

This section describes how to create a new "Hello" page in your
application.  The page displays whatever you pass to it. If you pass
nothing, it displays `Hello!`.

Чтобы этого добиться, вы определите маршрут и создадите
[обработчик](../structure/action.md), который выполнит задачу и сформирует
ответ. Затем вы улучшите решение, используя
[представление](../views/view.md) для построения ответа.

В этом руководстве вы узнаете три вещи:

1. Как создать обработчик, который отвечает на запрос.
2. Как связать URL с обработчиком.
3. Как использовать [представление (view)](../views/view.md), чтобы
   формировать содержимое ответа.

## Создание обработчика

В рамках задания «Hello» вы создадите класс-обработчик, который читает
параметр `message` из запроса и выводит это сообщение пользователю. Если
параметр `message` не передан, будет показано сообщение по умолчанию —
«Hello».

Создайте файл `src/Web/Echo/Action.php`:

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

## Настройка роутера

Теперь, чтобы связать ваш обработчик с URL, добавьте маршрут в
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

В примере выше вы связываете шаблон `/say[/{message}]` с
`\App\Web\Echo\Action`. При обработке запроса роутер создаёт экземпляр и
вызывает метод `__invoke()`. Часть `{message}` сохраняет всё, что указано в
этом месте, в параметр маршрута `message`. Квадратные скобки `[]` помечают
эту часть шаблона как необязательную.

Также вы задаёте этому маршруту имя `echo/say`, чтобы затем можно было
генерировать URL, ведущие на него.

## Проверка работы

После того как вы создадите обработчик и представление, откройте в браузере
`http://localhost/say/Hello+World`.

This URL displays a page with `The message is: Hello World`.

If you omit the `message` parameter in the URL, the page displays `The
message is: Hello!`.

## Создание шаблона представления

Обычно задача сложнее, чем просто вывести «hello world» требует рендеринга
более сложного HTML. В таких случаях удобно использовать шаблоны
представления: это скрипты, которые вы пишете, чтобы сформировать тело
ответа.

Для задания «Hello» создайте шаблон `src/Web/Echo/template.php`, который
выводит параметр `message`, полученный из метода обработчика:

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

Разумеется, в представление `say` можно добавить больше содержимого. Оно
может состоять из HTML-тегов, обычного текста и даже PHP-кода. Фактически,
сервис представлений выполняет `say` как PHP-скрипт.

Чтобы использовать представление, измените `src/Web/Echo/Action.php`:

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

Теперь снова откройте страницу в браузере. Вы увидите похожий текст, но уже
с применённым шаблоном.

Кроме того, вы разделили логику (как это работает) и представление (как это
выглядит). В больших приложениях это очень помогает справляться со
сложностью.

## Краткое содержание

In this section, you've touched the handler and template parts of the
typical web application.  You created a handler as part of a class to handle
a specific request. You also created a view to compose the response's
content. This example didn't need a separate data source because it used
only the `message` parameter.

Вы также познакомились с маршрутизацией в Yii — она служит мостом между
пользовательскими запросами и обработчиками.

В следующем разделе вы узнаете, как получать данные и добавить новую
страницу с HTML-формой.
