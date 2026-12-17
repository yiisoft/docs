# Интеграция с Sentry

## Что такое Sentry

[Sentry](https://sentry.io/) – это инструмент мониторинга и отладки производительности и стабильности.
Sentry представляет доступ к событиям, которые вы отправите туда из вашего приложения.

Developers most often use Sentry to monitor errors (exceptions).  You can
enrich errors with context to better understand the problem: - Request
arguments - Tags for grouping exceptions - Environment state: environment
variables, application state, and other global attributes

Полный список всех возможностей можно найти на официальном сайте:
https://sentry.io/welcome/

## Установка

### Установка пакета

Для установки нужного пакета установите пакет `yiisoft/yii-sentry` следующей
командой:

```shell
composer require yiisoft/yii-sentry --prefer-dist
```

### Установка HTTP-драйвера

Библиотека [`getsentry/sentry-php`](https://github.com/getsentry/sentry-php)
требует установки `php-http/httplug` пакета и любого HTTP-драйвера.
Для примеры используется адаптер `Guzzle`.

> Список всех адаптеров можно найти на [этой](https://docs.php-http.org/en/latest/clients.html#clients-adapters) странице.

Для установки пакетов выполните в консоли следующую команду:

```shell
composer require php-http/httplug php-http/guzzle7-adapter --prefer-dist
```

## Настройка

### Получение и сохранение токена

Далее сконфигурируем приложение.

Sign up for [Sentry](https://sentry.io) and create a project.

Далее в настройках проекта, на вкладке `General Settings`, найдите поле
`Security Token` и скопируйте оттуда значение.

Add this token to the package configuration. The default configuration file is
`config/packages/yiisoft/yii-sentry/config/params.php`.
Set the copied token as the value of the array element at `yiisoft/yii-sentry` => `options` => `dsn`. Example:

```diff
'yiisoft/yii-sentry' => [
    'enabled' => true,
    'options' => [
-        'dsn' => '',
+        'dsn' => 'ТОКЕН',
    ],
],
```

### Настройка HTTP-клиента

После установки HTTP-клиента, сконфигурируйте его.

Создайте файл `config/common/sentry.php` и положите в него следующий код:

```php
<?php

declare(strict_types=1);

return [
    \Http\Client\HttpClient::class => \GuzzleHttp\Client::class,
    \Http\Client\HttpAsyncClient::class => [
        'class' => \Http\Adapter\Guzzle7\Client::class,
        '__construct()' => [
            \Yiisoft\Factory\Definition\Reference::to(\Http\Client\HttpClient::class),
        ],
    ],
];
```

# Интеграция

### Веб

Sentry uses middleware to support `web`.

А это значит, что достаточно будет добавить `SentryMiddleware` в глобальный
список `middleware` в `config/web/application.php`:

```diff
return [
    Yiisoft\Yii\Web\Application::class => [
        '__construct()' => [
            'dispatcher' => DynamicReference::to(static function (Injector $injector) {
                return ($injector->make(MiddlewareDispatcher::class))
                    ->withMiddlewares(
                        [
                            Router::class,
                            SubFolder::class,
+                            SentryMiddleware::class,
                            ErrorCatcher::class,
                        ]
                    );
            }),
            'fallbackHandler' => Reference::to(NotFoundHandler::class),
        ],
    ],
];
```

### Консоль

Sentry поддерживает `console` в виде обработчика события
[ConsoleEvents::ERROR](https://symfony.com/doc/current/components/console/events.html#the-consoleevents-error-event).

Пакет предоставляет конфигурационный файл, который автоматически подписывает
приложение на это событие.
