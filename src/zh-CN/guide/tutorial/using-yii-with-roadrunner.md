# 在 Yii 中使用 RoadRunner

[RoadRunner](https://roadrunner.dev/) 是一个由 Golang 驱动的应用服务器，可以与 PHP 良好集成。它将 PHP 作为 worker 运行，
每个 worker 可以处理多个请求。这种操作模式通常称为
[事件循环](using-with-event-loop.md)，无需为每个请求重新初始化框架，
从而显著提升性能。

## 安装

RoadRunner works on Linux, macOS, and Windows. We recommend installing it
with Composer.

```
composer require yiisoft/yii-runner-roadrunner
```

After installation, run

```
./vendor/bin/rr get
```

这将下载可直接使用的 RoadRunner 服务器 `rr` 二进制文件。

## 配置

首先，我们需要配置服务器本身。创建 `/.rr.yaml` 并添加以下配置：

```yaml
version: '3'

server:
  command: "php worker.php"

rpc:
  listen: tcp://127.0.0.1:6001

http:
  address: :8080
  pool:
    debug: false # set to true for local development only
    supervisor:
      max_worker_memory: 192
  middleware: [static, gzip, headers, sendfile]
  static:
    dir:   "public"
    forbid: [".php", ".htaccess"]
  headers:
    response:
      "Cache-Control": "no-cache"

logs:
  mode: production
  level: warn
```

> [!INFO]
> 了解更多关于 TLS、HTTP/2、HTTP/3 配置和其他中间件的信息，请参阅 [RoadRunner 文档](https://docs.roadrunner.dev/docs/http/http)。

This configuration sets `worker.php` as the entry script. The server listens
on port 8080 and serves files from `public` as static files except for
`.php` and `.htaccess`. The `max_worker_memory` setting is a soft limit.  If
a worker exceeds 192 MB, it restarts after finishing its current request. We
also send an additional header.

## KV cache

You can use RoadRunner's [KV
plugin](https://docs.roadrunner.dev/docs/key-value/overview-kv) as PSR-16
cache storage. It is useful when the application already runs under
RoadRunner and needs a cache shared by workers.

Install the PHP bridge and Yii cache package:

```
composer require spiral/roadrunner-kv yiisoft/cache
```

Add a KV storage to `.rr.yaml`:

```yaml
kv:
  cache:
    driver: memory
    config:
      interval: 60
```

The `memory` driver stores values inside the RoadRunner process, so stopping
RoadRunner clears the data.  For persistent cache storage, use another KV
driver from the RoadRunner documentation.

Create `config/common/di/roadrunner-kv.php`:

```php
<?php

declare(strict_types=1);

use Psr\SimpleCache\CacheInterface as SimpleCacheInterface;
use Spiral\Goridge\RPC\RPC;
use Spiral\RoadRunner\KeyValue\Factory;
use Spiral\RoadRunner\KeyValue\StorageInterface;
use Yiisoft\Cache\Cache;
use Yiisoft\Cache\CacheInterface as YiiCacheInterface;

return [
    StorageInterface::class => static function (): StorageInterface {
        $factory = new Factory(RPC::create('tcp://127.0.0.1:6001'));

        return $factory->select('cache');
    },

    SimpleCacheInterface::class => StorageInterface::class,
    YiiCacheInterface::class => Cache::class,
];
```

Now services can use `Yiisoft\Cache\CacheInterface` the same way as with
other cache backends:

```php
use Yiisoft\Cache\CacheInterface;

final readonly class FeedService
{
    public function __construct(
        private CacheInterface $cache,
    ) {
    }

    public function latest(): array
    {
        return $this->cache->getOrSet('feed-latest', fn (): array => $this->loadLatest(), 60);
    }

    private function loadLatest(): array
    {
        return [];
    }
}
```

创建 `/worker.php`：

```php
<?php

declare(strict_types=1);

use App\Environment;
use Yiisoft\Yii\Runner\RoadRunner\RoadRunnerHttpApplicationRunner;

ini_set('display_errors', 'stderr');

require_once __DIR__ . '/src/bootstrap.php';

(new RoadRunnerHttpApplicationRunner(
    rootPath: __DIR__, 
    debug: Environment::appDebug(),
    checkEvents: Environment::appDebug(),
    environment: Environment::appEnv()
))->run();
```

## 启动服务器

要启动服务器，请执行以下命令：

```
./rr serve
```

## 关于 Worker 作用域

- Each worker has its own scope and memory. Workers don't share memory.
- A single worker shares its scope across the multiple requests it handles.
- 在事件循环的每次迭代中，所有依赖状态的服务都应进行重置。
