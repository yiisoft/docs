# 日志

Yii 依赖 [PSR-3 接口](https://www.php-fig.org/psr/psr-3/) 进行日志记录，因此您可以配置任何兼容
PSR-3 的日志库来完成实际工作。

Yii
提供了自己的日志记录器，具有高度的可定制性和可扩展性。使用它，您可以记录各种类型的消息，对其进行过滤，并将其收集到不同的目标中，例如文件或电子邮件。

使用 Yii 日志框架涉及以下步骤：
 
* 在代码的各个位置记录 [日志消息](#log-messages)；
* 在应用配置中配置 [日志目标](#log-targets)，以过滤和导出日志消息；
* Examine the filtered log messages that targets such as the Yii debugger
  export.

本节重点介绍前两个步骤。

## Default log destination

Yii3 application templates
([web](https://github.com/yiisoft/app/blob/master/config/common/di/logger.php)
and
[API](https://github.com/yiisoft/app-api/blob/master/config/common/di/logger.php))
configure `Yiisoft\Log\StreamTarget`, which writes to standard output
(`stdout`, or `php://stdout`) by default.  They don't create application log
files, such as `runtime/logs/app.log`.  `StreamTarget` also supports
standard error (`stderr`, or `php://stderr`), but you must configure it
explicitly.

This works well with Docker, which [collects container output](https://docs.docker.com/engine/logging/).
Use `docker logs <container>` to read it when the container's logging driver supports that command.

Without containers, the destination depends on how you start PHP and capture
its output.  For example, PHP-FPM discards worker output by default unless
you enable `catch_workers_output`.  See [web server logging
configuration](../../cookbook/configuring-webservers/general.md#application-logs).
To have Yii write application log files directly, configure a [file
target](#logging-to-files).

## Log Messages

要记录日志消息，您需要一个 PSR-3 日志记录器实例。需要写入日志消息的类应通过依赖注入的方式接收它：

```php
class MyService
{
    private $logger;
    
    public function __construct(\Psr\Log\LoggerInterface $logger)
    {
        $this->logger = $logger;    
    }
}
```

记录日志消息非常简单，只需调用以下对应不同日志级别的方法之一：

- `emergency` — 系统不可用。
- `alert` - Act immediately.  Example: Entire website down, database
  unavailable, etc.  This should trigger the SMS alerts and wake you up.
- `critical` — 严重状态。示例：应用程序组件不可用、意外异常。
- `error` - Runtime errors that don't require immediate action. You should
  normally log and monitor them.
- `warning` — 非错误的异常情况。示例：使用已废弃的 API、不当使用 API、不理想但不一定错误的情况。
- `notice` — 正常但值得关注的事件。
- `info` — 值得关注的事件。示例：用户登录、SQL 日志。
- `debug` — 详细的调试信息。

每个方法有两个参数。第一个是消息内容。第二个是上下文数组，通常包含不适合放入消息中但仍然重要的结构化数据。如果以异常作为上下文，应传入
"exception" 键。另一个特殊键是 "category"（分类），分类有助于更好地组织和过滤日志消息。

```php
use \Psr\Log\LoggerInterface;

final readonly class MyService
{
    public function __construct(
        private LoggerInterface $logger
    )
    {    
    }

    public function serve(): void
    {
        $this->logger->info('MyService is serving', ['context' => __METHOD__]);    
    }
}
```

在为消息选择分类时，可以采用层级命名方案，这将便于 [日志目标](#log-targets) 按分类过滤消息。一种简单而有效的命名方案是使用 PHP
魔术常量 `__METHOD__` 作为分类名称，Yii 框架核心代码也采用了这种方式。

The `__METHOD__` constant evaluates as the name of the method (prefixed with
the fully qualified class name) where the constant appears.  For example, if
you run the preceding line inside the `serve` method of
`App\Service\MyService`, the constant equals
`'App\\Service\\MyService::serve'`.

> [!IMPORTANT]
> 上述日志方法实际上是 [[\Psr\Log\LoggerInterface::log()]] 的快捷方式。

The PSR-3 package provides `\Psr\Log\NullLogger`, which has the same methods
but logs nothing.  With this logger, you can always assume a logger is
present and omit the `if ($logger !== null)` check.


## Log targets

A log target is an instance of a class that extends the
[[\Yiisoft\Log\Target]]. It filters the log messages by their severity
levels and categories and then exports them to some medium. For example, a
[[\Yiisoft\Log\Target\File\FileTarget|file target]] writes the filtered
messages to a file.  An [[Yiisoft\Log\Target\Email\EmailTarget|email
target]] sends them to the specified email addresses.

您可以通过 `\Yiisoft\Log\Logger` 构造函数配置多个日志目标并在应用中注册它们：

```php
use \Psr\Log\LogLevel;

$fileTarget = new \Yiisoft\Log\Target\File\FileTarget('/path/to/app.log');
$fileTarget->setLevels([LogLevel::ERROR, LogLevel::WARNING]);

$emailTarget = new \Yiisoft\Log\Target\Email\EmailTarget($mailer, ['to' => 'log@example.com']);
$emailTarget->setLevels([LogLevel::EMERGENCY, LogLevel::ALERT, LogLevel::CRITICAL]);
$emailTarget->setCategories(['Yiisoft\Cache\*']); 

$logger = new \Yiisoft\Log\Logger([
    $fileTarget,
    $emailTarget
]);
```

This example registers two log targets.

* 第一个目标选择 error 和 warning 消息并将其写入 `/path/to/app.log` 文件；
* 第二个目标选择分类名称以 `Yiisoft\Cache\` 开头的 emergency、alert 和 critical 消息，
并通过电子邮件发送给 `admin@example.com` 和 `developer@example.com`。

Yii 内置了以下日志目标。请参阅这些类的 API 文档了解如何配置和使用它们。

* [[\Yiisoft\Log\PsrTarget]]：将日志消息传递给另一个兼容 PSR-3 的日志记录器。
* [[\Yiisoft\Log\StreamTarget]]：将日志消息写入指定的输出流。
* [[\Yiisoft\Log\Target\Db\DbTarget]]：将日志消息保存到数据库。
* [[\Yiisoft\Log\Target\Email\EmailTarget]]：将日志消息发送到预先指定的电子邮件地址。
* [[\Yiisoft\Log\Target\File\FileTarget]]：将日志消息保存到文件。
* [[\Yiisoft\Log\Target\Syslog\SyslogTarget]]：通过调用 PHP 函数 `syslog()`
  将日志消息保存到系统日志。

### Logging to files

To write application logs to a file, install the file target package:

```shell
composer require yiisoft/log-target-file
```

In your application's `config/common/di/logger.php`, replace the
`StreamTarget` reference with `FileTarget`:

```php
use Psr\Log\LoggerInterface;
use Yiisoft\Definitions\ReferencesArray;
use Yiisoft\Log\Logger;
use Yiisoft\Log\Target\File\FileTarget;

return [
    LoggerInterface::class => [
        'class' => Logger::class,
        '__construct()' => [
            'targets' => ReferencesArray::from([
                FileTarget::class,
            ]),
        ],
    ],
];
```

The package's default configuration writes to `@runtime/logs/app.log` and
enables log rotation.  To change the path, set
`$params['yiisoft/log-target-file']['fileTarget']['file']` in
`config/common/params.php`.  Ensure that the PHP process can write to the
log directory, and keep it outside the web server's document root.

The file target package's default configuration also filters out `alert`,
`critical`, and `notice` messages.  The templates' `StreamTarget` accepts
all eight log levels. To keep that behavior, add the following entry to the
array that `config/common/params.php` returns:

```php
use Psr\Log\LogLevel;

return [
    // Other application parameters...
    'yiisoft/log-target-file' => [
        'fileTarget' => [
            'levels' => [
                LogLevel::EMERGENCY,
                LogLevel::ALERT,
                LogLevel::CRITICAL,
                LogLevel::ERROR,
                LogLevel::WARNING,
                LogLevel::NOTICE,
                LogLevel::INFO,
                LogLevel::DEBUG,
            ],
        ],
    ],
];
```

下面将介绍所有日志目标共有的功能。

### Message Filtering

对于每个日志目标，您可以配置其级别和分类，以指定该目标应处理哪些严重级别和分类的消息。

目标的 `setLevels()` 方法接受一个由一个或多个 `\Psr\Log\LogLevel` 常量组成的数组。

默认情况下，目标将处理*任意*严重级别的消息。

The target `setCategories()` method takes an array consisting of message
category names or patterns.  The target processes a message only if its
category matches a name or pattern in this array.  A category pattern is a
category name prefix with an asterisk `*` at its end. A category name
matches a category pattern if it starts with the same prefix of the
pattern. For example, `Yiisoft\Cache\Cache::set` and
`Yiisoft\Cache\Cache::get` both match the pattern `Yiisoft\Cache\*`.

默认情况下，目标将处理*任意*分类的消息。

Besides allowing the categories by the `setCategories()` method, you may
also deny certain categories by the `setExcept()` method.  The target skips
a message if its category matches a name or pattern in this property.
 
以下目标配置指定该目标只处理分类名称匹配 `Yiisoft\Cache\*` 或 `App\Exceptions\HttpException:*`
但不匹配 `App\Exceptions\HttpException:404` 的 error 和 warning 消息。

```php
$fileTarget = new \Yiisoft\Log\Target\File\FileTarget('/path/to/app.log');
$fileTarget->setLevels([LogLevel::ERROR, LogLevel::WARNING]);
$fileTarget->setCategories(['Yiisoft\Cache\*', 'App\Exceptions\HttpException:*']);
$fileTarget->setExcept(['App\Exceptions\HttpException:404']);
```

### Message Formatting

日志目标以特定格式导出过滤后的日志消息。例如，如果安装了 [[\Yiisoft\Log\Target\File\FileTarget]]
类的日志目标，可以在日志文件中找到类似如下的日志消息：

```
2020-12-05 09:27:52.223800 [info][application] Some message

Message context:

time: 1607160472.2238
memory: 4398536
category: 'application'
```

默认情况下，日志消息的格式如下：

```
Timestamp Prefix[Level][Category] Message Context
```

您可以通过调用 [[\Yiisoft\Log\Target::setFormat()|setFormat()]]
方法来自定义此格式，该方法接受一个返回自定义格式消息的 PHP 可调用对象。

```php
$fileTarget = new \Yiisoft\Log\Target\File\FileTarget('/path/to/app.log');

$fileTarget->setFormat(static function (\Yiisoft\Log\Message $message) {
    $category = strtoupper($message->context('category'));
    return "({$category}) [{$message->level()}] {$message->message()}";
});

$logger = new \Yiisoft\Log\Logger([$fileTarget]);
$logger->info('Text message', ['category' => 'app']);

// Result:
// (APP) [info] Text message
```

You can keep the default message format and still change the timestamp
format or add custom data.  Use the
[[\Yiisoft\Log\Target::setTimestampFormat()|setTimestampFormat()]] and
[[\Yiisoft\Log\Target::setPrefix()|setPrefix()]] methods.  The following
example changes the timestamp format and prefixes each message with the
current user ID.  It omits the IP address and session ID for privacy.

```php
$fileTarget = new \Yiisoft\Log\Target\File\FileTarget('/path/to/app.log');
$userId = '123e4567-e89b-12d3-a456-426655440000';

// Default: 'Y-m-d H: i: s.u'
$fileTarget->setTimestampFormat('D d F Y');
// Default: ''
$fileTarget->setPrefix(static fn () => "[{$userId}]");

$logger = new \Yiisoft\Log\Logger([$fileTarget]);
$logger->info('Text', ['category' => 'user']);

// Result:
// Fri 04 December 2020 [123e4567-e89b-12d3-a456-426655440000][info][user] Text
// Message context: ...
// Common context: ...
```

传递给 [[\Yiisoft\Log\Target::setFormat()|setFormat()]] 和
[[\Yiisoft\Log\Target::setPrefix()|setPrefix()]] 方法的 PHP 可调用对象具有以下签名：

```php
function (\Yiisoft\Log\Message $message, array $commonContext): string;
```

Besides message prefixes, log targets also append some common context information to each of the log messages.
You may adjust this behavior by calling target [[\Yiisoft\Log\Target::setCommonContext()|setCommonContext()]]
method, passing an array of data in the `key => value` format that you want to include.
For example, the following configuration tells the log target to append only the value of the
`$_SERVER` variable to log messages.

```php
$fileTarget = new \Yiisoft\Log\Target\File\FileTarget('/path/to/app.log');
$fileTarget->setCommonContext(['server' => $_SERVER]);
```


### Message Trace Level

在开发过程中，了解每条日志消息的来源通常很有必要。您可以通过如下方式调用
[[\Yiisoft\Log\Logger::setTraceLevel()|setTraceLevel()]] 方法来实现：

```php
$logger = new \Yiisoft\Log\Logger($targets);
$logger->setTraceLevel(3);
```

This configuration sets the trace level to 3. The logger appends up to three
levels of the call stack to each message at the point where it logs the
message. You can also set a list of paths to exclude from the trace by
calling the
[[\Yiisoft\Log\Logger::setExcludedTracePaths()|setExcludedTracePaths()]]
method.

```php
$logger = new \Yiisoft\Log\Logger($targets);
$logger->setExcludedTracePaths(['/path/to/file', '/path/to/folder']);
```

> [!IMPORTANT]
> 获取调用栈信息并非轻量操作。因此，您应仅在开发阶段
或调试应用程序时使用此功能。


### Message flushing and exporting

The [[\Yiisoft\Log\Logger|logger object]] keeps log messages in an array. To
limit the memory consumption by this array, the logger will flush the
recorded messages to the [log targets](#log-targets)  each time the array
accumulates a certain number of log messages. You can customize this number
by calling the [[\Yiisoft\Log\Logger::setFlushInterval()]] method:


```php
$logger = new \Yiisoft\Log\Logger($targets);
$logger->setFlushInterval(100); // default is 1000
```

> [!IMPORTANT]
> 消息刷新也会在应用程序结束时发生，
这确保日志目标能接收到完整的日志消息。

当 [[\Yiisoft\Log\Logger|日志对象]] 将日志消息刷新到 [日志目标](#log-targets) 时，
消息并不会立即被导出。消息导出只在日志目标
累积了一定数量的已过滤消息后才会发生。您可以通过调用各个
[日志目标](#log-targets) 的 [[\Yiisoft\Log\Target::setExportInterval()|setExportInterval()]] 方法
来自定义此数量，如下所示：

```php
$fileTarget = new \Yiisoft\Log\Target\File\FileTarget('/path/to/app.log');
$fileTarget->setExportInterval(100); // default is 1000
```

由于刷新和导出间隔的设置，默认情况下调用任何日志方法时，您不会立即在日志目标中看到该日志消息。这对某些长期运行的控制台应用程序可能是个问题。要使每条日志消息立即出现在日志目标中，应将刷新间隔和导出间隔都设置为
1，如下所示：

```php
$fileTarget = new \Yiisoft\Log\Target\File\FileTarget('/path/to/app.log');
$fileTarget->setExportInterval(1);

$logger = new \Yiisoft\Log\Logger([$fileTarget]);
$logger->setFlushInterval(1);
```

> [!NOTE]
> 频繁的消息刷新和导出会降低应用程序的性能。


### Toggling log targets

您可以通过调用日志目标的 [[\Yiisoft\Log\Target::enable()|enable()]] 和
[[\Yiisoft\Log\Target::disable()|disable()]] 方法来启用或禁用它。您可以通过日志目标配置或在代码中使用以下
PHP 语句来实现：

```php
$fileTarget = new \Yiisoft\Log\Target\File\FileTarget('/path/to/app.log');
$logger = new \Yiisoft\Log\Logger([$fileTarget, /*Other targets*/]);

foreach ($logger->getTargets() as $target) {
    if ($target instanceof \Yiisoft\Log\Target\File\FileTarget) {
        $target->disable();
    }
}
```

To check whether the log target is enabled, call the `isEnabled()` method.
You can also pass a callable to
[[\Yiisoft\Log\Target::setEnabled()|setEnabled()]] to decide dynamically
whether to enable the log target.


### Creating new targets

创建新的日志目标类非常简单。您主要需要实现 [[\Yii\Log\Target::export()]]
抽象方法，该方法负责将所有累积的日志消息发送到指定的介质。

以下受保护的方法也可在子目标中使用：

- `getMessages` — 获取日志消息列表（[[\Yii\Log\Message]] 实例）。
- `getFormattedMessages` — 获取格式化为字符串的日志消息列表。
- `formatMessages` — 获取所有日志消息格式化后的单个字符串。
- `getCommonContext` — 获取包含公共上下文数据的 `key => value` 格式数组。

更多详情，请参阅包中包含的任意日志目标类。

> [!TIP]
> 无需自己创建日志记录器，您可以通过 [[\Yii\Log\PsrTarget]] 使用任何兼容 PSR-3 的日志库，
例如 [Monolog](https://github.com/Seldaek/monolog)。

```php
/**
 * @var \Psr\Log\LoggerInterface $psrLogger
 */

$psrTarget = new \Yiisoft\Log\PsrTarget($psrLogger);
$logger = new \Yiisoft\Log\Logger([$psrTarget]);

$logger->info('Text message');
```
