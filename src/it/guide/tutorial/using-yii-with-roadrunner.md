# Using Yii with RoadRunner

[RoadRunner](https://roadrunner.dev/) is a Golang-powered application server that integrates well with PHP. It runs
it as workers and each worker may handle multiple requests. Such an operation mode is often called
[event loop](using-with-event-loop.md) and allows not re-initializing a framework for each request that improves
performance significantly.

## Installation

RoadRunner works on Linux, macOS, and Windows. We recommend installing it
with Composer.

```
composer require yiisoft/yii-runner-roadrunner
```

After installation, run

```
./vendor/bin/rr get
```

That would download ready to use RoadRunner server `rr` binary.

## Configuration

First, we need to configure the server itself. Create `/.rr.yaml` and add
the following config:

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
> Read more about TLS, HTTP/2, HTTP/3 configuration and other middleware [on the RoadRunner docs](https://docs.roadrunner.dev/docs/http/http).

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

Create `/worker.php`:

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

## Starting a server

To start a server, execute the following command:

```
./rr serve
```

## On worker scope

- Each worker has its own scope and memory. Workers don't share memory.
- A single worker shares its scope across the multiple requests it handles.
- At each iteration of the event loop, every service that depends on state
  should be reset.
