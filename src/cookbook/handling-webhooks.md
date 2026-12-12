# Handling webhooks

A webhook lets another service notify your application about an event. For example, a payment provider
can send a `POST` request when a customer pays an invoice.

This recipe uses the [Yii application template](https://github.com/yiisoft/app) and SQLite with `pdo_sqlite`.
The action verifies the request and saves the event for a worker. If the provider sends the same event twice,
the worker still gets a single record.

## Request format

The example provider sends a JSON body such as `{"id":"evt_42","type":"invoice.paid"}` over HTTPS.
The event ID stays the same across retries. The provider sends two headers with each attempt:

- `X-Webhook-Timestamp` contains the current Unix timestamp in seconds.
- `X-Webhook-Signature` contains `sha256=` followed by the hexadecimal HMAC-SHA256 digest of the timestamp,
  a period, and the exact request body. The provider and your application share a secret key.

Use your provider's verification library or follow its signing instructions. In this example, signing the body
also protects the event ID. An unsigned header can't reliably identify a duplicate.

## Route

Follow [Disabling CSRF protection](disabling-csrf-protection.md) to move `CsrfTokenMiddleware` from the
global middleware list to your route group. The provider authenticates requests with a signature,
so skip the group's CSRF check for the webhook route only.

In `config/common/routes.php`, add the route to the group alongside your existing routes:

```php
use App\Web\Webhook\IncomingWebhookAction;
use Yiisoft\Csrf\CsrfTokenMiddleware;
use Yiisoft\Router\Group;
use Yiisoft\Router\Route;

return [
    Group::create()
        ->middleware(CsrfTokenMiddleware::class)
        ->routes(
            // Existing routes...
            Route::post('/webhooks/example')
                ->disableMiddleware(CsrfTokenMiddleware::class)
                ->action(IncomingWebhookAction::class)
                ->name('webhook/example'),
        ),
];
```

## Store incoming events

Create a writable SQLite database outside the web root and run this statement once:

```sql
CREATE TABLE webhook_event (
    id TEXT PRIMARY KEY NOT NULL,
    payload TEXT NOT NULL,
    processed_at TEXT
);
```

Create `src/Web/Webhook/WebhookInbox.php`:

```php
<?php

declare(strict_types=1);

namespace App\Web\Webhook;

use PDO;

final readonly class WebhookInbox
{
    private PDO $database;

    public function __construct(string $databasePath)
    {
        $this->database = new PDO('sqlite:' . $databasePath);
    }

    public function store(string $id, string $payload): void
    {
        $statement = $this->database->prepare(
            'INSERT INTO webhook_event (id, payload) VALUES (:id, :payload) ON CONFLICT (id) DO NOTHING',
        );
        $statement->execute(['id' => $id, 'payload' => $payload]);
    }
}
```

The database checks the primary key and inserts the event in one statement. Even if two requests arrive
at the same time, only one can insert the event. Other database errors still raise an exception.

## Action

Create `src/Web/Webhook/IncomingWebhookAction.php`:

```php
<?php

declare(strict_types=1);

namespace App\Web\Webhook;

use InvalidArgumentException;
use JsonException;
use Psr\Http\Message\ResponseFactoryInterface;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Yiisoft\Http\Status;

use function abs;
use function ctype_digit;
use function hash_equals;
use function hash_hmac;
use function is_array;
use function is_string;
use function json_decode;
use function str_starts_with;
use function time;

use const JSON_THROW_ON_ERROR;

final readonly class IncomingWebhookAction
{
    public function __construct(
        private ResponseFactoryInterface $responseFactory,
        private WebhookInbox $inbox,
        private string $webhookSecret,
    ) {
        if ($webhookSecret === '') {
            throw new InvalidArgumentException('Set the webhook secret.');
        }
    }

    public function __invoke(ServerRequestInterface $request): ResponseInterface
    {
        $payload = (string) $request->getBody();
        $signature = $request->getHeaderLine('X-Webhook-Signature');
        $timestamp = $request->getHeaderLine('X-Webhook-Timestamp');

        if (!$this->isFreshTimestamp($timestamp)) {
            return $this->responseFactory->createResponse(Status::BAD_REQUEST);
        }

        if (!$this->isValidSignature($payload, $timestamp, $signature)) {
            return $this->responseFactory->createResponse(Status::FORBIDDEN);
        }

        try {
            $event = json_decode($payload, true, 512, JSON_THROW_ON_ERROR);
        } catch (JsonException) {
            return $this->responseFactory->createResponse(Status::BAD_REQUEST);
        }

        if (!is_array($event) || !is_string($event['id'] ?? null) || $event['id'] === '') {
            return $this->responseFactory->createResponse(Status::BAD_REQUEST);
        }

        $this->inbox->store($event['id'], $payload);

        return $this->responseFactory->createResponse(Status::ACCEPTED);
    }

    private function isFreshTimestamp(string $timestamp): bool
    {
        return ctype_digit($timestamp) && abs(time() - (int) $timestamp) <= 300;
    }

    private function isValidSignature(string $payload, string $timestamp, string $signature): bool
    {
        if (!str_starts_with($signature, 'sha256=')) {
            return false;
        }

        $expected = 'sha256=' . hash_hmac('sha256', $timestamp . '.' . $payload, $this->webhookSecret);

        return hash_equals($expected, $signature);
    }
}
```

Verify the raw body before decoding JSON. Re-encoding the data can change whitespace or escaping and
invalidate the signature. The five-minute window assumes that the provider signs each retry with a fresh
timestamp and that both clocks are in sync.

## Configure the services

Set `WEBHOOK_SECRET` to the secret from the provider. Add the following entry to the array returned by
`config/common/params.php`. Adjust the path to point to the database you created.

```php
'app/webhook' => [
    'secret' => $_ENV['WEBHOOK_SECRET'] ?? '',
    'databasePath' => dirname(__DIR__, 2) . '/runtime/webhooks.sqlite',
],
```

Create `config/common/di/webhook.php`:

```php
<?php

declare(strict_types=1);

use App\Web\Webhook\IncomingWebhookAction;
use App\Web\Webhook\WebhookInbox;

/** @var array $params */

return [
    IncomingWebhookAction::class => [
        '__construct()' => [
            'webhookSecret' => $params['app/webhook']['secret'],
        ],
    ],
    WebhookInbox::class => [
        '__construct()' => [
            'databasePath' => $params['app/webhook']['databasePath'],
        ],
    ],
];
```

## Handle retries and process events

The action returns `202 Accepted` after SQLite saves the event or confirms that it already exists.
It returns `400` for an invalid timestamp, malformed JSON, or a missing or invalid event ID, and `403`
for a missing or invalid signature.

Let storage failures reach Yii's error handler so the provider receives a `5xx` response. Check your
provider's retry policy. For example, GitHub doesn't automatically retry failed deliveries.
See [Redelivering webhooks] for how to request another attempt.

[Redelivering webhooks]: https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/redelivering-webhooks

Run a single worker that reads rows where `processed_at IS NULL`. Validate the event type and data
before acting on them. Set `processed_at` only after successful processing. Keep the row for at least the provider's
redelivery period so a late retry can't insert it again.

A worker can stop after applying a change but before marking the event as processed. For changes in the
same database, apply the change and mark the event in one transaction. For an external service that
supports idempotency keys, pass the event ID as the key so a retry doesn't repeat the operation.
