# Running background tasks and cron jobs

Suppose administrators can schedule email newsletters in your
application. Every minute, a console command checks for newsletters due to
go out. Sending one newsletter to thousands of subscribers can take several
minutes.  If a second run starts before the first finishes, some subscribers
might receive the newsletter twice.

Use a lock to prevent overlapping runs, make retries safe, and choose
**one** way to schedule the command.

- On a Linux host with systemd, use a [timer](#run-with-a-systemd-timer). It
  prevents overlapping runs of the same service and sends output to the
  journal by default.
- If you already use [cron](#run-with-cron), schedule the command directly
  on the host.
- With Docker Compose or Swarm, run
  [Supercronic](#run-with-supercronic-in-docker-compose-or-swarm)  in a
  dedicated container.
- To define schedules in PHP, see [Yii
  Scheduler](https://github.com/yiisoft/scheduler) or the [Symfony Scheduler
  integration
  guide](../third-party-integrations/symfony-scheduler-integration-guide.md).
  Yii Scheduler supports a single cron entry with `schedule:run` or a
  long-running worker with `schedule:work`.  It doesn't have a stable
  release yet.

## Make retries safe

A lock prevents two runs from sending emails at the same time. It can't tell
you which subscribers already received a newsletter if a deployment
interrupts the command halfway through.

Store one delivery record per newsletter and subscriber. Enforce a unique
key on that pair. On each run, find newsletters due **at or before** the
current time and send only pending deliveries. Mark each delivery as sent
after the mail provider accepts the message.

If the command stops between those two steps, the next run might send a
duplicate. If your provider supports idempotency keys, use the same delivery
ID for every attempt to send that message.

## Create the console command

In the [Yii application template](https://github.com/yiisoft/app), define
the contract for your mail service in
`src/Console/NewsletterSenderInterface.php`.

```php
<?php

declare(strict_types=1);

namespace App\Console;

interface NewsletterSenderInterface
{
    /** Returns the number of individual emails sent. */
    public function sendDueNewsletters(): int;
}
```

Implement this interface in your application, for example in
`App\Mail\NewsletterSender`. Let failures propagate so the console
application can report them. Bind the implementation in
`config/common/di/newsletters.php`.

```php
<?php

declare(strict_types=1);

use App\Console\NewsletterSenderInterface;
use App\Mail\NewsletterSender;

return [
    NewsletterSenderInterface::class => NewsletterSender::class,
];
```

## Prevent overlapping runs

Yii console commands extend Symfony's `Command`. Use Symfony Console's
[`LockableTrait`](https://symfony.com/doc/current/console/lockable_trait.html)
so scheduled and manual runs acquire the same lock. Install the Symfony Lock
component in your application.

```shell
composer require symfony/lock
```

Create `src/Console/SendNewslettersCommand.php`.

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

#[AsCommand(name: 'app:send-newsletters', description: 'Sends scheduled newsletters.')]
final class SendNewslettersCommand extends Command
{
    use LockableTrait;

    public function __construct(private readonly NewsletterSenderInterface $newsletterSender)
    {
        parent::__construct();
    }

    protected function execute(InputInterface $_input, OutputInterface $output): int
    {
        if (!$this->lock()) {
            $output->writeln('Another process is sending newsletters.');

            return ExitCode::OK;
        }

        try {
            $count = $this->newsletterSender->sendDueNewsletters();
            $output->writeln("Emails sent: $count");

            return ExitCode::OK;
        } finally {
            $this->release();
        }
    }
}
```

By default, `lock()` uses the command name and returns immediately if
another run holds the lock.  The command skips that run and exits with
`0`. The `finally` block releases the lock even if sending fails.

The trait uses `SemaphoreStore` when the PHP `sysvsem` extension is available and `FlockStore` otherwise.
Run the command as the same user with the same PHP configuration and access to the same system semaphores
or temporary directory. If you host several applications or environments together, pass an application-specific
name such as `$this->lock('example-prod:send-newsletters')` to keep their locks separate.

Add the following entry to the array in `config/console/commands.php`. The
template already imports `App\Console` with `use App\Console;`.

```php
'app:send-newsletters' => Console\SendNewslettersCommand::class,
```

Run the command from the application root with a test mail transport before
scheduling it.

```shell
php ./yii app:send-newsletters --no-interaction
```

A successful run exits with `0`, even when no newsletters are due. An
uncaught exception produces a non-zero exit code.  See [Console
applications](../../guide/tutorial/console-applications.md) for more about
registering commands.

## Run with a systemd timer

Save the service as
`/etc/systemd/system/yii-send-newsletters.service`. Adjust the user,
application directory, and PHP binary for your installation. The service
user needs write access to the application's `runtime` directory.

```ini
[Unit]
Description=Send scheduled newsletters

[Service]
Type=oneshot
TimeoutStartSec=15min
User=www-data
WorkingDirectory=/var/www/example.com/current
Environment=APP_ENV=prod
ExecStart=/usr/bin/php ./yii app:send-newsletters --no-interaction
```

Choose a `TimeoutStartSec` value that gives your largest batch time to
finish. This example stops a stuck command after 15 minutes so that future
runs can proceed.

Save the timer as `/etc/systemd/system/yii-send-newsletters.timer`. The
matching filename tells systemd which service to start.

```ini
[Unit]
Description=Run the Yii newsletter sender every minute

[Timer]
OnCalendar=*-*-* *:*:00
AccuracySec=1s
Persistent=true

[Install]
WantedBy=timers.target
```

`AccuracySec=1s` narrows the scheduling window to one second. Enable the
timer and inspect the schedule and service output.

```shell
sudo systemctl daemon-reload
sudo systemctl enable --now yii-send-newsletters.timer
systemctl list-timers yii-send-newsletters.timer
journalctl -u yii-send-newsletters.service
```

If the service is still running when the timer fires, systemd leaves it
running. If the timer was inactive for one or more scheduled runs,
`Persistent=true` triggers one catch-up run when the timer starts again. For
a manual run, use `sudo systemctl start yii-send-newsletters.service` so the
same overlap protection applies.

## Run with cron

The command handles locking, so cron can invoke it directly. Keep the log
outside the release directory.  Create the log directory once during
deployment. Replace `www-data` with the user and group that run the command.

```shell
sudo install -d -o www-data -g www-data -m 0750 /var/www/example.com/shared/jobs
```

Define the environment variables in that user's crontab. Adapt the paths to
your server.

```txt
APP_ENV=prod
JOBS=/var/www/example.com/shared/jobs
* * * * * (cd /var/www/example.com/current && /usr/bin/php ./yii app:send-newsletters --no-interaction) >> "$JOBS/newsletters.log" 2>&1
```

This entry redirects standard output and standard error to the log. Cron
doesn't send a notification based on the exit code alone. Rotate the log and
monitor the time of the last successful run.

## Run with Supercronic in Docker Compose or Swarm

Run one [Supercronic](https://github.com/aptible/supercronic) service
alongside your web containers.  Use the same application image for both
services so they run the same code. You can then scale the web service
without starting more schedulers.

Create `docker/crontab` in the application repository. Supercronic runs the
command as the container user, inherits the container environment, and
writes job output to the container logs.

```txt
* * * * * php ./yii app:send-newsletters --no-interaction
```

The Yii application template excludes most files from the Docker build
context. Add this line to `.dockerignore` so Docker can copy the crontab.

```txt
!/docker/crontab
```

In `docker/Dockerfile`, add the following instructions to the `prod` stage
before `USER www-data`.  This example pins the Linux AMD64 binary and
verifies its checksum. For another architecture, use the matching binary and
SHA-256 checksum from the [Supercronic
releases](https://github.com/aptible/supercronic/releases).  The `-test`
flag checks the crontab syntax during the build without running the job.

```dockerfile
ADD --chmod=0755 --checksum=sha256:e618162b8c48b42027460defcfebf68349011c99c65e263a9965623a035be48f \
    https://github.com/aptible/supercronic/releases/download/v0.2.52/supercronic-linux-amd64 \
    /usr/local/bin/supercronic
COPY docker/crontab /etc/supercronic.crontab
RUN supercronic -test /etc/supercronic.crontab
```

Rebuild the application image. Add the `scheduler` service to your Compose
file, using the same `IMAGE` and `IMAGE_TAG` values as the web service. Give
the scheduler access to the environment variables, secrets, and networks it
needs to reach your database and mail provider.

```yaml
services:
  scheduler:
    image: ${IMAGE}:${IMAGE_TAG}
    working_dir: /app
    entrypoint: ["/usr/local/bin/supercronic", "/etc/supercronic.crontab"]
    environment:
      APP_ENV: prod
    restart: unless-stopped
    stop_grace_period: 15m
```

By default, Supercronic waits for the previous run of a job to finish before
starting the next one.  Keep the command lock to cover manual runs in the
same container. During shutdown, Supercronic waits for active jobs to
finish. Choose a `stop_grace_period` long enough for your largest batch.

### Docker Compose

Start the scheduler and follow its logs.

```shell
docker compose up -d scheduler
docker compose logs -f scheduler
```

### Docker Swarm

For [Docker Swarm](docker-swarm.md), include the same `scheduler` service in
your stack file.  Replace `restart: unless-stopped` with this `deploy` block
under `services.scheduler`. Keep `stop_grace_period` at the service level.

```yaml
deploy:
  replicas: 1
  restart_policy:
    condition: any
  update_config:
    order: stop-first
  rollback_config:
    order: stop-first
```

Keep one scheduler replica regardless of how many web replicas you run. With
`stop-first`, Swarm stops the old scheduler before starting its replacement
during an update or rollback. The new scheduler picks up any overdue
newsletters on its next run.

Push the image to a registry that all eligible nodes can access. Export
`IMAGE` and `IMAGE_TAG` in your shell and run the following commands on a
Swarm manager. Replace `stack.yml` and `example` with your stack file and
name.

```shell
docker stack deploy -c stack.yml example
docker service logs -f example_scheduler
```

A single replica doesn't guarantee exclusive access during a network
partition. Use a [shared lock](#coordinate-multiple-containers-or-servers)
if two nodes could send the same newsletter.

## Coordinate multiple containers or servers

Run the scheduler on one host when possible. Separate containers can have
isolated semaphores and temporary directories even on the same host. If
multiple containers or servers can run the command, configure the trait's
`$lockFactory` with a [shared Symfony Lock
store](https://symfony.com/doc/current/lock.html#available-stores)  and use
the same lock name on every instance.

If other commands or workers also send newsletters, put the lock around the
shared operation in the mail service instead. [Yii
Mutex](https://github.com/yiisoft/mutex) provides a `Synchronizer` for this
purpose. It supports
[PostgreSQL](https://github.com/yiisoft/mutex-pdo-pgsql) and
[Redis](https://github.com/yiisoft/mutex-redis).  For locks with an
expiration time, account for the longest expected run.

Log failures with a delivery ID so you can investigate retries without
storing email contents or credentials.  For long-running batches, review the
[log flush and export
intervals](../../guide/runtime/logging.md#message-flushing-and-exporting).
