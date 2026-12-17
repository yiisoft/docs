# Application Workflow

After installing Yii, you have a working Yii application.  This section
introduces the application's built-in functionality, code structure, and
request handling.

请注意，与框架本身不同，安装项目模板后，它就完全属于你了。你可以自由地添加或删除代码，并根据需要进行整体更改。

## Functionality

安装的应用程序只包含一个页面，可通过 `http://localhost/` 访问。它共享一个通用布局，你可以在其他页面上重用。

<!--
你还应该在浏览器窗口底部看到一个工具栏。
这是 Yii 提供的有用的[调试工具](https://github.com/yiisoft/yii-debug)，用于记录和显示大量
调试信息，例如日志消息、响应状态、运行的数据库查询等。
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

## 应用结构

应用程序中最重要的目录和文件是（假设应用程序的根目录是 `app`）：

```
assets/                 资源包源文件。
config/                 配置文件。
    common/             通用配置和 DI 定义。
    console/            控制台特定配置。
    environments/       环境特定配置（dev/test/prod）。
    web/                Web 特定配置。
docker/                 Docker 特定文件。
public/                 可从互联网公开访问的文件。
    assets/             已发布/编译的资源。
    index.php           入口脚本。
runtime/                运行时生成的文件。
src/                    应用程序源代码。
    Console/            控制台命令。
    Shared/             Web 和控制台应用程序之间共享的代码。
    Web/                Web 特定代码（动作、处理器、布局）。
        Shared/         共享的 Web 组件。
            Layout/     布局组件和模板。
    Environment.php     环境配置类。
tests/                  应用程序的 Codeception 测试集。
    Console/            控制台命令测试。
    Functional/         功能测试。
    Unit/               单元测试。
    Web/                Web 动作测试。
vendor/                 已安装的 Composer 包。
Makefile                make 命令的配置。
yii                     控制台应用程序入口点。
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

根据你使用的中间件，应用程序的行为可能会有所不同。默认情况下，路由器使用请求的 URL 和配置来选择处理器并执行它以生成响应。

你可以从 [yiisoft/app
包文档](https://github.com/yiisoft/app/blob/master/README.md)中了解更多关于应用程序模板的信息。

## Request Lifecycle

下图显示了应用程序如何处理请求。

```mermaid
flowchart LR
  user[用户客户端] --> index
  index[index.php] --> DI[初始化依赖容器]
  config[配置] -.-> DI
  DI --> RequestFactory[请求工厂]
  RequestFactory -->|请求| app[应用程序]
  app -->|请求| middleware[中间件]
  middleware -->|请求| router[路由器]
  router -->|请求| action[动作处理器]
  action -->|响应| emitter[SapiEmitter]
  router -->|响应| emitter
  middleware -->|响应| emitter
  app -->|响应| emitter
  emitter --> user
```

1. 用户向 [入口脚本](../structure/entry-script.md) `public/index.php` 发出请求。
2. 入口脚本在应用程序运行器的帮助下加载容器 [配置](../concept/configuration.md)，并创建处理请求所需的
   [应用程序](../structure/application.md) 实例和服务。
3. 请求工厂根据来自用户的原始请求创建请求对象。
4. 应用程序将请求对象传递给配置的中间件数组。其中之一通常是路由器。
5. 路由器根据请求和配置确定要执行的处理器。
6. 处理器可能会加载一些数据，可能来自数据库。
7. 处理器使用数据形成响应。可以直接形成，也可以借助视图包。
8. 发射器接收响应并负责将响应发送到用户的浏览器。
