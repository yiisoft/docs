# Ajuste de desempenho

Your environment, your code, and Yii itself all affect application
performance.  This section covers the main factors and explains how to
adjust them to improve performance.


## Otimizando o ambiente PHP

Um ambiente PHP bem configurado é importante. Para obter o máximo de
desempenho:

- Use a versão estável mais recente do PHP. Versões principais do PHP podem
  trazer ganhos de desempenho significativos.
- Ative o cache de bytecode com o
  [Opcache](https://secure.php.net/opcache).  O cache de bytecode evita o
  tempo gasto para analisar e incluir os scripts PHP a cada requisição.
- [Ajuste o cache do
  `realpath()`](https://github.com/samdark/realpath_cache_tuner).
- Garanta que o [XDebug](https://xdebug.org/) não esteja instalado no
  ambiente de produção.
- Experimente o [preload do PHP 7](https://wiki.php.net/rfc/preload).

## Otimizando o seu código

Além da configuração do ambiente, há otimizações no nível do código que
podem melhorar o desempenho da aplicação:

- Fique atento à [complexidade dos
  algoritmos](https://en.wikipedia.org/wiki/Time_complexity).  Preste
  atenção especial a loops `foreach` dentro de `foreach`, mas também ao uso
  de [funções PHP
  pesadas](https://stackoverflow.com/questions/2473989/list-of-big-o-for-php-functions)
  dentro de loops.
- [Acelerando o
  array_merge()](https://www.exakat.io/speeding-up-array_merge/)
- [Mova aquele foreach() para dentro do
  método](https://www.exakat.io/move-that-foreach-inside-the-method/)
- [Uso de memória de arrays, classes e classes
  anônimas](https://www.exakat.io/array-classes-and-anonymous-memory-usage/)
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

## Usando técnicas de cache

You can use various caching techniques to significantly improve the
performance of your application. For example, if users enter Markdown,
consider caching the parsed result. This avoids parsing the same text on
every request.  See the [Caching](../caching/overview.md) section to learn
about the caching support provided by Yii.


## Otimizando o armazenamento de sessões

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

## Otimizando bancos de dados

Executar consultas e buscar dados no banco de dados costuma ser o principal
gargalo de desempenho de uma aplicação web. Embora técnicas de [cache de
dados](../caching/data.md) possam amenizar o impacto, elas não resolvem
totalmente o problema. Quando o banco de dados tem uma quantidade enorme de
dados e os dados em cache ficam inválidos, buscar os dados mais recentes
pode ficar caro demais sem um bom projeto de banco de dados e de consultas.

To improve query performance, create indexes on the table columns you filter
by.  For example, if you look up user records by `username`, create an index
on `username`. An index can make SELECT queries much faster, but it slows
down INSERT, UPDATE, and DELETE queries.

Para consultas complexas, é recomendável criar views no banco de dados para
economizar o tempo de análise e preparação da consulta.

Por último, mas não menos importante, use `LIMIT` nas suas consultas
`SELECT`. Isso evita buscar uma quantidade excessiva de dados no banco e
esgotar a memória alocada para o PHP.


## Otimizando o autoloader do Composer

The Composer autoloader loads most third-party class files. Consider
optimizing it with the following command.

```
composer dumpautoload -o
```

Além disso, você pode considerar o uso de [class maps
autoritativos](https://getcomposer.org/doc/articles/autoloader-optimization.md#optimization-level-2-a-authoritative-class-maps)
e do [cache
APCu](https://getcomposer.org/doc/articles/autoloader-optimization.md#optimization-level-2-b-apcu-cache).
Note que essas duas otimizações podem ou não ser adequadas ao seu caso.


## Processando dados offline

Quando uma requisição envolve operações que consomem muitos recursos, pense
em formas de executá-las em modo offline, sem fazer os usuários esperarem
que terminem.

Há dois métodos para processar dados offline: pull e push.

In the pull method, whenever a request involves some complex operation, you
create a task and save it in a persistent storage, such as a database. You
then use a separate process (such as a cron job) to pull the tasks and
process them.  This method is straightforward to implement, but the process
must poll the task storage periodically.  Polling too infrequently can delay
processing significantly. Polling too often adds substantial overhead.

The push method uses a message queue such as RabbitMQ, ActiveMQ, or Amazon
SQS to manage tasks.  Adding a task to the queue starts the process that
handles tasks or notifies it that work is available.

## Usando preload

Since PHP 7.4.0, you can configure PHP to preload scripts into the opcache
when the engine starts.  You can read more in the
[documentation](https://www.php.net/manual/en/opcache.preloading.php)  and
the corresponding [RFC](https://wiki.php.net/rfc/preload).

Note que o equilíbrio ideal entre desempenho e memória pode variar conforme
a aplicação. "Pré-carregar tudo" pode ser a estratégia mais fácil, mas não
necessariamente a melhor.

Por exemplo, fizemos um benchmark simples do template de aplicação
[yiisoft/app](https://github.com/yiisoft/app): sem preload e com preload de
todo o class map do Composer.

### Benchmarks de preload

O benchmark do template de aplicação inclui a configuração das classes para
as dependências injetadas no script de bootstrap.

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

#### Resultados dos testes

| Benchmark          | Preloaded files | Opcache memory used | Per request memory used | Time per request | Requests per second |
|--------------------|-----------------|---------------------|-------------------------|------------------|---------------------|
| Without preloading | 0               | 12.32 MB            | 1.71 MB                 | 27.63 ms         | 36.55 rq/s          |
| With preloading    | 825             | 17.86 MB            | 1.82 MB                 | 26.21 ms         | 38.42 rq/s          |

As you can see, the test results aren't much different, since this is just a
clean application template that contains a few classes. See the [Composer
issue](https://github.com/composer/composer/issues/7777)  for more
discussion of preloading, including benchmarks.

## Profiling de desempenho

Faça o profiling do seu código para encontrar os gargalos de desempenho e
tomar as medidas adequadas.  As seguintes ferramentas de profiling podem ser
úteis:

<!-- - [Yii debug toolbar and debugger](https://github.com/yiisoft/yii2-debug/blob/master/docs/guide/README.md) -->

- [Blackfire](https://blackfire.io/)
- [XHProf](https://secure.php.net/manual/en/book.xhprof.php)
- [Profiler do XDebug](https://xdebug.org/docs/profiler)
