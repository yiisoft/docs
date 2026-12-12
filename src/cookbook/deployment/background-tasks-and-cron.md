# Running background tasks and cron jobs

Suppose your application sends each user a daily email digest at 8 AM in their local time zone.
Every minute, a console command finds and sends the digests that are due.

A large batch might take longer than a minute, and a deployment might interrupt a run.
Make the command safe to retry, then choose **one** way to schedule it.

- On a Linux host with systemd, use a [timer](#run-with-a-systemd-timer). It prevents overlapping runs of the
  same service and sends output to the journal by default.
- If you already use [cron](#run-with-cron), schedule the command directly on the host or through Docker Compose.
- If you want to define schedules in PHP, see the
  [Symfony Scheduler integration guide](../third-party-integrations/symfony-scheduler-integration-guide.md).

## Make retries safe

Have the command find all unsent digests due **at or before** the current time. Looking only at the current minute
would lose work whenever a run is skipped. Store one record per recipient and digest period, enforce a unique key on
that pair, and mark each record as sent after the mail provider accepts it.

A crash between delivery and recording success can still cause a duplicate. If your provider supports idempotency
keys, reuse the same key for each attempt to send a given record. A lock alone can't close this gap.

## Create the console command

In the [Yii application template](https://github.com/yiisoft/app), define the contract for your mail service in
`src/Console/DigestSenderInterface.php`.

```php
<?php

declare(strict_types=1);

namespace App\Console;

interface DigestSenderInterface
{
    /** Returns the number of digests sent. */
    public function sendDueDigests(): int;
}
```

Implement this interface in your application, for example in `App\Mail\DigestSender`. Let failures propagate so
the console application can report them. Bind the implementation in `config/common/di/digests.php`.

```php
<?php

declare(strict_types=1);

use App\Console\DigestSenderInterface;
use App\Mail\DigestSender;

return [
    DigestSenderInterface::class => DigestSender::class,
];
```

## Prevent overlapping runs

Yii console commands extend Symfony's `Command`. Use Symfony Console's
[`LockableTrait`](https://symfony.com/doc/current/console/lockable_trait.html) so scheduled and manual runs
acquire the same lock. Install the Symfony Lock component in your application.

```shell
composer require symfony/lock
```

Create `src/Console/SendDigestsCommand.php`.

```php
<?php

declare(strict_types=1);

namespace App\Console;

use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Command\LockableTrait;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;
use Yiisoft\Yii\Console\ExitCode;

#[AsCommand(name: 'app:send-digests', description: 'Sends due email digests.')]
final class SendDigestsCommand extends Command
{
    use LockableTrait;

    public function __construct(private readonly DigestSenderInterface $digestSender)
    {
        parent::__construct();
    }

    protected function execute(InputInterface $_input, OutputInterface $output): int
    {
        if (!$this->lock()) {
            $output->writeln('Another digest run is still active.');

            return ExitCode::OK;
        }

        try {
            $count = $this->digestSender->sendDueDigests();
            $output->writeln("Digests sent: $count");

            return ExitCode::OK;
        } finally {
            $this->release();
        }
    }
}
```

By default, `lock()` uses the command name and returns immediately if another run holds the lock.
The command skips that run and exits with `0`. The `finally` block releases the lock even if sending fails.

The trait uses `SemaphoreStore` when the PHP `sysvsem` extension is available and `FlockStore` otherwise.
Run the command as the same user with the same PHP configuration and access to the same system semaphores
or temporary directory. If you host several applications or environments together, pass an application-specific
name such as `$this->lock('example-prod:send-digests')` to keep their locks separate.

Add the following entry to the array in `config/console/commands.php`. The template already imports
`App\Console` with `use App\Console;`.

```php
'app:send-digests' => Console\SendDigestsCommand::class,
```

Run the command from the application root with a test mail transport before scheduling it.

```shell
php ./yii app:send-digests --no-interaction
```

A successful run exits with `0`, even when no digests are due. An uncaught exception produces a non-zero exit code.
See [Console applications](../../guide/tutorial/console-applications.md) for more about registering commands.

## Run with a systemd timer

Save the service as `/etc/systemd/system/yii-send-digests.service`. Adjust the user, application directory, and PHP
binary for your installation. The service user needs write access to the application's `runtime` directory.

```ini
[Unit]
Description=Send due Yii digests

[Service]
Type=oneshot
TimeoutStartSec=15min
User=www-data
WorkingDirectory=/var/www/example.com/current
Environment=APP_ENV=prod
ExecStart=/usr/bin/php ./yii app:send-digests --no-interaction
```

Set `TimeoutStartSec` above the longest expected batch duration. This example stops a stuck command after
15 minutes so that future runs can proceed.

Save the timer as `/etc/systemd/system/yii-send-digests.timer`. The matching filename tells systemd which service to start.

```ini
[Unit]
Description=Run the Yii digest sender every minute

[Timer]
OnCalendar=*-*-* *:*:00
AccuracySec=1s
Persistent=true

[Install]
WantedBy=timers.target
```

`AccuracySec=1s` narrows the scheduling window to one second. Enable the timer and inspect the schedule and
service output.

```shell
sudo systemctl daemon-reload
sudo systemctl enable --now yii-send-digests.timer
systemctl list-timers yii-send-digests.timer
journalctl -u yii-send-digests.service
```

If the service is still running when the timer fires, systemd leaves it running. If the timer was inactive for one
or more scheduled runs, `Persistent=true` triggers one catch-up run when the timer starts again. For a manual run,
use `sudo systemctl start yii-send-digests.service` so the same overlap protection applies.

## Run with cron

The command handles locking, so cron can invoke it directly. Keep the log outside the release directory.
Choose the account that will own the crontab before creating the directory.

- For PHP on the host, use the application account, such as `www-data`.
- For Docker Compose, use a separate deployment account that can already run Docker and read the Compose project.
  Keep the web server account out of the [Docker group](https://docs.docker.com/engine/install/linux-postinstall/),
  which grants root-level privileges on a host running the standard Docker daemon.

Run this once during deployment, replacing `www-data` with the chosen user and group.

```shell
sudo install -d -o www-data -g www-data -m 0750 /var/www/example.com/shared/jobs
```

In that user's crontab, set the environment explicitly. Adapt the paths to your server.

```txt
APP_ENV=prod
JOBS=/var/www/example.com/shared/jobs
* * * * * (cd /var/www/example.com/current && /usr/bin/php ./yii app:send-digests --no-interaction) >> "$JOBS/digests.log" 2>&1
```

For Docker Compose, use the deployment account's crontab. Keep the environment settings above and replace the
scheduled line with the following. It assumes the Compose file is in the application root and the running service
is named `app`. The command acquires its lock inside the container. The shell redirects output to the host log.
Use `-T` to disable terminal allocation.

```txt
* * * * * (cd /var/www/example.com/current && /usr/bin/docker compose exec -T -e APP_ENV=prod app php ./yii app:send-digests --no-interaction) >> "$JOBS/digests.log" 2>&1
```

Rotate the log and monitor the time of the last successful run. Cron doesn't automatically alert you about a
non-zero exit code, and the redirection above sends both output streams to the log.

## Coordinate multiple containers or servers

Run the scheduler on one host when possible. Separate containers can have isolated semaphores and temporary
directories even on the same host. If multiple containers or servers can run the command, configure the trait's
`$lockFactory` with a [shared Symfony Lock store](https://symfony.com/doc/current/lock.html#available-stores)
and use the same lock name on every instance.

If other commands or workers also send digests, put the lock around the shared operation in the mail service
instead. [Yii Mutex](https://github.com/yiisoft/mutex) provides a `Synchronizer` for this purpose, with drivers for
[PostgreSQL](https://github.com/yiisoft/mutex-pdo-pgsql) and [Redis](https://github.com/yiisoft/mutex-redis).
For locks with an expiration time, account for the longest expected run.

Log failures with a digest identifier so you can investigate retries without storing email contents or credentials.
For long-running batches, review the [log flush and export intervals](../../guide/runtime/logging.md#message-flushing-and-exporting).
