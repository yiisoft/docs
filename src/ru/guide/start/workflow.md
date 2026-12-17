# Application Workflow

After installing Yii, you have a working Yii application.  This section
introduces the application's built-in functionality, code structure, and
request handling.

Обратите внимание, что в отличие от самого фреймворка, после установки
шаблона проекта он полностью принадлежит вам. Вы можете свободно добавлять
или удалять код и в целом изменять его в соответствии с вашими
потребностями.

## Functionality

Установленное приложение содержит только одну страницу, доступную по адресу
`http://localhost/`. Она использует общий макет, который можно повторно
использовать на других страницах.

<!--
Вы также должны увидеть панель инструментов в нижней части окна браузера.
Это полезный [инструмент отладки](https://github.com/yiisoft/yii-debug), предоставляемый Yii, который позволяет
записывать и отображать большое количество отладочной информации, такой как сообщения журнала, статусы ответов,
выполненные запросы к базе данных и многое другое.
-->

The project also includes a console script. Run it with `./yii` or, in case
of Docker, `make yii`.  Use this script to run background and maintenance
tasks for the application, which the [Console Application
Section](../tutorial/console-applications.md) describes.

## Experimental debugger

Yii has a debugger that can collect debug data for web requests and expose
it through the [Yii Dev
Panel](https://yiisoft.github.io/yii-dev-panel/). The debugger is a work in
progress. It isn't released as a stable package, and its API, routes, and
setup may change or be deprecated.

To try the current development version, install the debug API package:

```shell
composer require yiisoft/yii-debug-api:^3.0@dev
```

Enable debug mode in `.env`:

```dotenv
APP_DEBUG=true
```

The package registers its routes automatically. Start the application and
open `/debug` to check that the debug API is available. Then open [Yii Dev
Panel](https://yiisoft.github.io/yii-dev-panel/) and set your application
URL there.

> [!CAUTION]
> Use debug mode for local development. In production, keep `APP_DEBUG=false` and don't expose debug routes publicly.

## Структура приложения

Наиболее важные каталоги и файлы приложения (предполагается, что корневым
каталогом приложения является `app`):

```
assets/                 Исходные файлы наборов ресурсов.
config/                 Файлы конфигурации.
    common/             Общая конфигурация и определения DI.
    console/            Конфигурация для консольного приложения.
    environments/       Конфигурация для различных окружений (dev/test/prod).
    web/                Конфигурация для веб-приложения.
docker/                 Файлы, специфичные для Docker.
public/                 Файлы, доступные из интернета.
    assets/             Опубликованные/скомпилированные ресурсы.
    index.php           Входной скрипт.
runtime/                Файлы, создаваемые во время выполнения.
src/                    Исходный код приложения.
    Console/            Консольные команды.
    Shared/             Код, общий для веб- и консольного приложений.
    Web/                Код, специфичный для веб-приложения (действия, обработчики, макеты).
        Shared/         Общие веб-компоненты.
            Layout/     Компоненты и шаблоны макетов.
    Environment.php     Класс конфигурации окружения.
tests/                  Набор тестов Codeception для приложения.
    Console/            Тесты консольных команд.
    Functional/         Функциональные тесты.
    Unit/               Модульные тесты.
    Web/                Тесты веб-действий.
vendor/                 Установленные пакеты Composer.
Makefile                Конфигурация для команды make.
yii                     Точка входа консольного приложения.
```

In general, the files in the application fall into two groups: those under
`app/public` and those under other directories. A browser can access files
in `app/public` directly over HTTP.  Keep files in other directories
private.

Each application has an entry script `public/index.php`, the only
web-accessible PHP script in the application.  The entry script uses an
[application runner](https://github.com/yiisoft/yii-runner) and a PSR-7
package to create an object that represents the incoming request. It passes
this object to an [application](../structure/application.md)  instance. The
application executes a set of middleware sequentially to process the
request.  It then passes the result to the emitter, which sends the response
to the browser.

В зависимости от используемых middleware поведение приложения может
различаться. По умолчанию маршрутизатор использует запрошенный URL и
конфигурацию для выбора обработчика и его выполнения с целью формирования
ответа.

Дополнительную информацию о шаблоне приложения можно найти в [документации
пакета yiisoft/app](https://github.com/yiisoft/app/blob/master/README.md).

## Request Lifecycle

Следующая диаграмма показывает, как приложение обрабатывает запрос.

```mermaid
flowchart LR
  user[User's client] --> index
  index[index.php] --> DI[Initialize Dependency Container]
  config[configs] -.-> DI
  DI --> RequestFactory[RequestFactory]
  RequestFactory -->|Request| app[Application]
  app -->|Request| middleware[Middleware]
  middleware -->|Request| router[Router]
  router -->|Request| action[Action Handler]
  action -->|Response| emitter[SapiEmitter]
  router -->|Response| emitter
  middleware -->|Response| emitter
  app -->|Response| emitter
  emitter --> user
```

1. Пользователь отправляет запрос во [входной
   скрипт](../structure/entry-script.md) `public/index.php`.
2. Входной скрипт с помощью application runner загружает
   [конфигурацию](../concept/configuration.md) контейнера и создает
   экземпляр [приложения](../structure/application.md), а также сервисы,
   необходимые для обработки запроса.
3. Фабрика запросов создает объект запроса на основе необработанного
   запроса, полученного от пользователя.
4. Приложение передает объект запроса через настроенный набор
   middleware. Одним из них, как правило, является маршрутизатор.
5. Маршрутизатор определяет, какой обработчик следует выполнить, на основе
   запроса и конфигурации.
6. Обработчик может загрузить данные, например из базы данных.
7. Обработчик формирует ответ, используя данные — либо напрямую, либо с
   помощью пакета представлений.
8. Эмиттер получает ответ и отвечает за его отправку в браузер пользователя.
