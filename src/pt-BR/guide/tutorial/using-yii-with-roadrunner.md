# Usando o Yii com RoadRunner

O [RoadRunner](https://roadrunner.dev/) é um servidor de aplicação escrito em Go que se integra bem ao PHP. Ele roda
o PHP como workers, e cada worker pode atender várias requisições. Esse modo de operação costuma ser chamado de
[event loop](using-with-event-loop.md) e evita reinicializar o framework a cada requisição, o que melhora
bastante o desempenho.

## Instalação

RoadRunner works on Linux, macOS, and Windows. We recommend installing it
with Composer.

```
composer require yiisoft/yii-runner-roadrunner
```

After installation, run

```
./vendor/bin/rr get
```

Isso baixa o binário `rr` do servidor RoadRunner, pronto para uso.

## Configuração

Primeiro, precisamos configurar o próprio servidor. Crie `/.rr.yaml` e
adicione a seguinte configuração:

```yaml
version: '3'

server:
  command: "php worker.php"

rpc:
  listen: tcp://127.0.0.1:6001

http:
  address: :8080
  pool:
    debug: false # defina como true apenas no desenvolvimento local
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
> Saiba mais sobre configuração de TLS, HTTP/2, HTTP/3 e outros middlewares [na documentação do RoadRunner](https://docs.roadrunner.dev/docs/http/http).

This configuration sets `worker.php` as the entry script. The server listens
on port 8080 and serves files from `public` as static files except for
`.php` and `.htaccess`. The `max_worker_memory` setting is a soft limit.  If
a worker exceeds 192 MB, it restarts after finishing its current request. We
also send an additional header.

## Cache KV

You can use RoadRunner's [KV
plugin](https://docs.roadrunner.dev/docs/key-value/overview-kv) as PSR-16
cache storage. It is useful when the application already runs under
RoadRunner and needs a cache shared by workers.

Instale a ponte PHP e o pacote de cache do Yii:

```
composer require spiral/roadrunner-kv yiisoft/cache
```

Adicione um armazenamento KV ao `.rr.yaml`:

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

Crie `config/common/di/roadrunner-kv.php`:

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

Agora os serviços podem usar `Yiisoft\Cache\CacheInterface` do mesmo jeito
que com outros backends de cache:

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

Crie `/worker.php`:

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

## Iniciando o servidor

Para iniciar o servidor, execute o seguinte comando:

```
./rr serve
```

## Sobre o escopo do worker

- Each worker has its own scope and memory. Workers don't share memory.
- A single worker shares its scope across the multiple requests it handles.
- A cada iteração do event loop, todo serviço que depende de estado deve ser
  redefinido.
