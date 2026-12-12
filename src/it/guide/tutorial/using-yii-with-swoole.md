# Using Yii with Swoole

[Swoole](https://www.swoole.com/) is a PHP extension with a built-in HTTP server.
The [Yii Swoole runner](https://github.com/yiisoft/yii-runner-swoole) starts a Yii application in each worker
and reuses it across requests. It converts incoming requests to PSR-7, runs the application, and sends the responses
through Swoole.

## Installation

The runner requires PHP 8.2–8.5 CLI and the native Swoole 6 extension
(`ext-swoole`) version 6.2.0 or later.  For HTTP/2, use Swoole 6.3 or
later. The runner doesn't support OpenSwoole.

Install the extension through PECL.

```shell
pecl install swoole
```

If PECL doesn't enable the extension automatically, add the following line
to the `php.ini` used by the CLI.

```ini
extension=swoole.so
```

Check which version PHP loads.

```shell
php --ri swoole
```

The Swoole project also provides a [Docker
image](https://github.com/swoole/docker-swoole).

Until the first stable release, install the development version in your Yii
application.

```shell
composer require yiisoft/yii-runner-swoole:dev-master
```

Once a stable release is available, use `composer require
yiisoft/yii-runner-swoole`.

## Creating the server

Create `server.php` in the application root. This example uses
`App\Environment` and `src/bootstrap.php` from the `yiisoft/app` and
`yiisoft/app-api` templates.

```php
<?php

declare(strict_types=1);

use App\Environment;
use Yiisoft\Yii\Runner\Swoole\SwooleApplicationRunner;

require_once __DIR__ . '/src/bootstrap.php';

$runner = new SwooleApplicationRunner(
    rootPath: __DIR__,
    debug: Environment::appDebug(),
    checkEvents: Environment::appDebug(),
    environment: Environment::appEnv(),
    settings: [
        'worker_num' => 4,
        'max_request' => 10_000,
    ],
);
$runner->run();
```

This configuration starts four workers. Swoole recycles each worker after
about 10,000 requests.  The runner passes `settings` to
`Swoole\Http\Server::set()`.

## Starting the server

Run the following command from the application root.

```shell
php server.php
```

Open `http://127.0.0.1:9501/` in your browser. Press Ctrl+C to stop the
server.  Restart it after changing application code or configuration.

By default, the server listens on `127.0.0.1` port `9501`. For local
development with Docker, pass `host: '0.0.0.0'` to `SwooleApplicationRunner`
inside the container and publish the port only on the host's loopback
interface with `docker run -p 127.0.0.1:9501:9501` followed by the image
name.

The example serves plain HTTP. For public access, keep the Swoole listener
on a private network behind a reverse proxy that terminates TLS, or
configure TLS directly on the Swoole listener. Use HTTPS for the entire
session to protect credentials and session cookies.

## Worker state

Each worker handles one request at a time. The runner disables coroutine
request handling because overlapping requests would share the same Yii
container. Increase `worker_num` to handle more requests concurrently.

After each request, the runner calls `Yiisoft\Di\StateResetter::reset()`,
even if request handling fails.  Keep request-specific data out of shared
services or configure those services to reset their state.  See [Using Yii
with an event loop](using-with-event-loop.md) for examples.

## Sessions

If you use sessions, close the session before the request ends and reset any
services that retain session data.  Native PHP sessions share state within a
worker. If you start your own coroutines, avoid accessing sessions from
overlapping coroutines. Changing the session storage handler to Redis
doesn't isolate that state.

See the [Swoole
guidance](https://github.com/swoole/swoole-src/issues/4478#issuecomment-962840796)
and the [Yii session
discussion](https://github.com/yiisoft/session/issues/25).
