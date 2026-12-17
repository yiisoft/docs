# Performance tuning

Your environment, your code, and Yii itself all affect application
performance.  This section covers the main factors and explains how to
adjust them to improve performance.


## Optimizing your PHP Environment

A well-configured PHP environment is important. To get maximum performance:

- Use the latest stable PHP version. Major releases of PHP may bring
  significant performance improvements.
- Enable bytecode caching with [Opcache](https://secure.php.net/opcache).
  Bytecode caching avoids the time spent on parsing and including PHP
  scripts for every incoming request.
- [Tune `realpath()`
  cache](https://github.com/samdark/realpath_cache_tuner).
- Make sure [XDebug](https://xdebug.org/) isn't installed in the production
  environment.
- Try [PHP 7 preloading](https://wiki.php.net/rfc/preload).

## Optimizing your code

Beyond environment configuration, there are code-level optimizations that
can improve your application's performance:

- Look out for [algorithm
  complexity](https://en.wikipedia.org/wiki/Time_complexity).  Especially
  give attention to `foreach` within `foreach` loops but look out for using
  [heavy PHP
  functions](https://stackoverflow.com/questions/2473989/list-of-big-o-for-php-functions)
  in loops as well.
- [Speeding up
  array_merge()](https://www.exakat.io/speeding-up-array_merge/)
- [Move that foreach() inside the
  method](https://www.exakat.io/move-that-foreach-inside-the-method/)
- [Array, classes and anonymous classes memory
  usage](https://www.exakat.io/array-classes-and-anonymous-memory-usage/)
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

Executing DB queries and fetching data from databases are often the main
performance bottleneck in a Web application. Although using [data
caching](../caching/data.md) techniques may ease the performance hit, it
doesn't fully solve the problem. When the database has enormous amounts of
data and the cached data are invalid, fetching the latest data could be
prohibitively expensive without a proper database and query design.

To improve query performance, create indexes on the table columns you filter
by.  For example, if you look up user records by `username`, create an index
on `username`. An index can make SELECT queries much faster, but it slows
down INSERT, UPDATE, and DELETE queries.

For complex DB queries, it's recommended that you create database views to
save the query parsing and preparation time.

Last but not least, use `LIMIT` in your `SELECT` queries. This avoids
fetching an overwhelming amount of data from the database and exhausting the
memory allocated to PHP.


## Optimizing composer autoloader

The Composer autoloader loads most third-party class files. Consider
optimizing it with the following command.

```
composer dumpautoload -o
```

Additionally, you may consider using [authoritative class
maps](https://getcomposer.org/doc/articles/autoloader-optimization.md#optimization-level-2-a-authoritative-class-maps)
and [APCu
cache](https://getcomposer.org/doc/articles/autoloader-optimization.md#optimization-level-2-b-apcu-cache).
Note that both optimizations may or may not be suitable for your particular
case.


## Processing data offline

When a request involves some resource-intensive operations, you should think
of ways to perform those operations in offline mode without having users
wait for them to finish.

There are two methods to process data offline: pull and push.

In the pull method, whenever a request involves some complex operation, you
create a task and save it in a persistent storage, such as a database. You
then use a separate process (such as a cron job) to pull the tasks and
process them.  This method is straightforward to implement, but the process
must poll the task storage periodically.  Polling too infrequently can delay
processing significantly. Polling too often adds substantial overhead.

The push method uses a message queue such as RabbitMQ, ActiveMQ, or Amazon
SQS to manage tasks.  Adding a task to the queue starts the process that
handles tasks or notifies it that work is available.

## Using preloading

Since PHP 7.4.0, you can configure PHP to preload scripts into the opcache
when the engine starts.  You can read more in the
[documentation](https://www.php.net/manual/en/opcache.preloading.php)  and
the corresponding [RFC](https://wiki.php.net/rfc/preload).

Note that the optimal tradeoff between performance and memory may vary with
the application. "Preload everything" may be the easiest strategy, but not
necessarily the best strategy.

For example, we conducted a simple
[yiisoft/app](https://github.com/yiisoft/app) application template
benchmark.  Without preloading and with preloading of the entire composer
class map.

### Preloading benchmarks

The application template benchmark includes configuring classes to injected
dependencies in the bootstrap script.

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

#### Test results

| Benchmark          | Preloaded files | Opcache memory used | Per request memory used | Time per request | Requests per second |
|--------------------|-----------------|---------------------|-------------------------|------------------|---------------------|
| Without preloading | 0               | 12.32 MB            | 1.71 MB                 | 27.63 ms         | 36.55 rq/s          |
| With preloading    | 825             | 17.86 MB            | 1.82 MB                 | 26.21 ms         | 38.42 rq/s          |

As you can see, the test results aren't much different, since this is just a
clean application template that contains a few classes. See the [Composer
issue](https://github.com/composer/composer/issues/7777)  for more
discussion of preloading, including benchmarks.

## Performance profiling

You should profile your code to find out the performance bottlenecks and
take appropriate measures accordingly.  The following profiling tools may be
useful:

<!-- - [Yii debug toolbar and debugger](https://github.com/yiisoft/yii2-debug/blob/master/docs/guide/README.md) -->

- [Blackfire](https://blackfire.io/)
- [XHProf](https://secure.php.net/manual/en/book.xhprof.php)
- [XDebug profiler](https://xdebug.org/docs/profiler)
