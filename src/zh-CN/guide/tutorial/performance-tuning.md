# 性能调优

Your environment, your code, and Yii itself all affect application
performance.  This section covers the main factors and explains how to
adjust them to improve performance.


## Optimizing your PHP Environment

合理配置 PHP 环境至关重要。为获得最佳性能，建议：

- 使用最新稳定版 PHP。PHP 的主要版本通常会带来显著的性能提升。
- 通过 [Opcache](https://secure.php.net/opcache) 启用字节码缓存。字节码缓存可避免在每次请求时重复解析和加载
  PHP 脚本的开销。
- [调优 `realpath()` 缓存](https://github.com/samdark/realpath_cache_tuner)。
- 确保生产环境中未安装 [XDebug](https://xdebug.org/)。
- 尝试 [PHP 7 预加载](https://wiki.php.net/rfc/preload)。

## Optimizing your code

除环境配置外，代码层面的优化同样能提升应用程序性能：

- 注意 [算法复杂度](https://en.wikipedia.org/wiki/Time_complexity)。尤其要留意 `foreach`
  嵌套循环，同时也要避免在循环中使用[高开销的 PHP
  函数](https://stackoverflow.com/questions/2473989/list-of-big-o-for-php-functions)。
- [加速 array_merge()](https://www.exakat.io/speeding-up-array_merge/)
- [将 foreach()
  移入方法内部](https://www.exakat.io/move-that-foreach-inside-the-method/)
- [数组、类与匿名类的内存占用](https://www.exakat.io/array-classes-and-anonymous-memory-usage/)
- Use fully qualified function names with leading backslashes to optimize
  opcache performance.  When calling [certain global
  functions](https://github.com/php/php-src/blob/944b6b6bbd6f05ad905f5f4ad07445792bee4027/Zend/zend_compile.c#L4291-L4353)
  from within a namespace, PHP first searches in the current namespace
  before falling back to the global namespace.  A leading backslash tells
  PHP to use the global function directly. For example, use `\count()`
  instead of `count()` to avoid the namespace lookup and improve opcache
  efficiency.  This optimization is best implemented automatically using
  tools like [PHP-CS-Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer)
  with the `native_function_invocation` rule.

These optimizations make a significant difference only when the code runs
frequently, as in large loops or batch processing.

## Using caching techniques

You can use various caching techniques to significantly improve the
performance of your application. For example, if users enter Markdown,
consider caching the parsed result. This avoids parsing the same text on
every request.  See the [Caching](../caching/overview.md) section to learn
about the caching support provided by Yii.


## Optimizing session storage

By default, PHP stores session data in files. It locks the session file when it opens the session and releases
the lock when you call `$session->close()` or the request ends. Other requests that need the same session must
wait for the first request to release the lock. File storage works well for development and may suit small projects.
For large numbers of concurrent requests, consider a storage system such as Redis.

You can do this by [configuring PHP via
php.ini](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-redis-server-as-a-session-handler-for-php-on-ubuntu-14-04)
or [implementing
SessionHandlerInterface](https://www.sitepoint.com/saving-php-sessions-in-redis/)
and configuring session service as follows:

```php
\Yiisoft\Session\SessionInterface::class => [
    'class' => \Yiisoft\Session\Session::class,
    '__construct()' => [[], $myCustomSessionHandler],
],
```

## Optimizing databases

执行数据库查询和从数据库获取数据通常是 Web
应用程序的主要性能瓶颈。尽管使用[数据缓存](../caching/data.md)技术可以缓解性能压力，但并不能彻底解决问题。当数据库中的数据量极大且缓存数据失效时，如果没有合理的数据库和查询设计，获取最新数据的代价可能会非常高昂。

To improve query performance, create indexes on the table columns you filter
by.  For example, if you look up user records by `username`, create an index
on `username`. An index can make SELECT queries much faster, but it slows
down INSERT, UPDATE, and DELETE queries.

对于复杂的数据库查询，建议创建数据库视图以节省查询解析和准备的时间。

最后同样重要的一点是，在 `SELECT` 查询中使用 `LIMIT`，以避免从数据库获取过量数据而耗尽 PHP 分配的内存。


## Optimizing composer autoloader

The Composer autoloader loads most third-party class files. Consider
optimizing it with the following command.

```
composer dumpautoload -o
```

此外，您还可以考虑使用
[权威类映射](https://getcomposer.org/doc/articles/autoloader-optimization.md#optimization-level-2-a-authoritative-class-maps)
和 [APCu
缓存](https://getcomposer.org/doc/articles/autoloader-optimization.md#optimization-level-2-b-apcu-cache)。请注意，这两种优化不一定适用于所有情况。


## Processing data offline

当某个请求涉及资源密集型操作时，应考虑以离线方式执行这些操作，避免让用户等待其完成。

离线处理数据有两种方式：拉取（pull）和推送（push）。

In the pull method, whenever a request involves some complex operation, you
create a task and save it in a persistent storage, such as a database. You
then use a separate process (such as a cron job) to pull the tasks and
process them.  This method is straightforward to implement, but the process
must poll the task storage periodically.  Polling too infrequently can delay
processing significantly. Polling too often adds substantial overhead.

The push method uses a message queue such as RabbitMQ, ActiveMQ, or Amazon
SQS to manage tasks.  Adding a task to the queue starts the process that
handles tasks or notifies it that work is available.

## 使用预加载

Since PHP 7.4.0, you can configure PHP to preload scripts into the opcache
when the engine starts.  You can read more in the
[documentation](https://www.php.net/manual/en/opcache.preloading.php)  and
the corresponding [RFC](https://wiki.php.net/rfc/preload).

请注意，性能与内存之间的最优权衡因应用程序而异。“预加载所有内容”可能是最简单的策略，但未必是最佳策略。

例如，我们对 [yiisoft/app](https://github.com/yiisoft/app)
应用程序模板进行了简单基准测试，分别测试了未启用预加载和预加载整个 Composer 类映射两种情况。

### 预加载基准测试

该应用程序模板基准测试包含在引导脚本中配置依赖注入的相关类。

For both variants, we ran
[ApacheBench](https://httpd.apache.org/docs/2.4/programs/ab.html)  with the
following parameters.

```shell
ab -n 1000 -c 10 -t 10
```

We also turned off debug mode, used an optimized
[Composer](https://getcomposer.org) autoloader, and omitted development
dependencies.

```shell
composer install --optimize-autoloader --no-dev
```

For the preloading variant, we preloaded the entire Composer class map (825
files).

```php
$files = require 'vendor/composer/autoload_classmap.php';

foreach (array_unique($files) as $file) {
    opcache_compile_file($file);
}
```

#### 测试结果

| Benchmark          | Preloaded files | Opcache memory used | Per request memory used | Time per request | Requests per second |
|--------------------|-----------------|---------------------|-------------------------|------------------|---------------------|
| Without preloading | 0               | 12.32 MB            | 1.71 MB                 | 27.63 ms         | 36.55 rq/s          |
| With preloading    | 825             | 17.86 MB            | 1.82 MB                 | 26.21 ms         | 38.42 rq/s          |

As you can see, the test results aren't much different, since this is just a
clean application template that contains a few classes. See the [Composer
issue](https://github.com/composer/composer/issues/7777)  for more
discussion of preloading, including benchmarks.

## Performance profiling

应对代码进行性能分析以找出瓶颈，并采取相应措施。以下分析工具可能对您有所帮助：

<!-- - [Yii debug toolbar and debugger](https://github.com/yiisoft/yii2-debug/blob/master/docs/guide/README.md) -->

- [Blackfire](https://blackfire.io/)
- [XHProf](https://secure.php.net/manual/en/book.xhprof.php)
- [XDebug 分析器](https://xdebug.org/docs/profiler)
