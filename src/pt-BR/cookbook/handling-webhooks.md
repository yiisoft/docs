# Handling webhooks

A webhook lets another service notify your application about an event. For
example, a payment provider can send a `POST` request when a customer pays
an invoice.

This recipe uses the [Yii application
template](https://github.com/yiisoft/app). The action verifies the request
signature and timestamp, then passes the invoice and event IDs to your
application.

## Request format

The example provider sends a JSON body over HTTPS:

```json
{"id":"evt_42","type":"invoice.paid","invoice_id":"inv_7"}
```

The event ID stays the same across retries. The provider sends two headers
with each attempt:

- `X-Webhook-Timestamp` contains the current Unix timestamp in seconds.
- `X-Webhook-Signature` contains `sha256=` followed by the hexadecimal
  HMAC-SHA256 digest of the timestamp, a period, and the exact request
  body. The provider and your application share a secret key.

Use your provider's verification library or follow its signing
instructions. In this example, signing the body also protects the event
ID. An unsigned header can't reliably identify a duplicate.

## Route

Follow [Disabling CSRF protection](disabling-csrf-protection.md) to move
`CsrfTokenMiddleware` from the global middleware list to your route
group. The provider authenticates requests with a signature, so skip the
group's CSRF check for the webhook route only.

In `config/common/routes.php`, add the route to the group alongside your
existing routes:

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

## Action

The example assumes your application has an `App\Billing\InvoiceService`
with a `markPaid(string $invoiceId, string $eventId)` method. Replace this
service and method with your own.  The action ignores events other than
`invoice.paid`.

Create `src/Web/Webhook/IncomingWebhookAction.php`:

```php
<?php

declare(strict_types=1);

namespace App\Web\Webhook;

use App\Billing\InvoiceService;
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
        private InvoiceService $invoiceService,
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

        if (!is_array($event) || !is_string($event['type'] ?? null) || $event['type'] === '') {
            return $this->responseFactory->createResponse(Status::BAD_REQUEST);
        }

        if ($event['type'] === 'invoice.paid') {
            $invoiceId = $event['invoice_id'] ?? null;
            $eventId = $event['id'] ?? null;
            if (!is_string($invoiceId) || $invoiceId === '' || !is_string($eventId) || $eventId === '') {
                return $this->responseFactory->createResponse(Status::BAD_REQUEST);
            }

            $this->invoiceService->markPaid($invoiceId, $eventId);
        }

        return $this->responseFactory->createResponse(Status::NO_CONTENT);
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

Verify the raw body before decoding JSON. Re-encoding the data can change
whitespace or escaping and invalidate the signature. The five-minute window
assumes that the provider signs each retry with a fresh timestamp and that
both clocks are in sync.

## Configure the secret

Set `WEBHOOK_SECRET` to the secret from the provider. Add the following
entry to the array returned by `config/common/params.php`.

```php
'app/webhook' => [
    'secret' => $_ENV['WEBHOOK_SECRET'] ?? '',
],
```

Create `config/common/di/webhook.php`:

```php
<?php

declare(strict_types=1);

use App\Web\Webhook\IncomingWebhookAction;

/** @var array $params */

return [
    IncomingWebhookAction::class => [
        '__construct()' => [
            'webhookSecret' => $params['app/webhook']['secret'],
        ],
    ],
];
```

## Handle retries and duplicates

The action returns `204 No Content` after the service finishes or when the
application ignores an event.  It returns `400` for an invalid timestamp or
payload and `403` for a missing or invalid signature.

A provider might send the same event twice, even if your application
processed it successfully.  For example, the provider might miss the
response. The timestamp check still allows both requests within the
five-minute window.

Make `markPaid()` idempotent so repeating the call has the same effect as
calling it once.  For example, change the invoice status only if the invoice
is still unpaid. If you track event IDs in a database, record the ID and
update the invoice in one transaction. Enforce uniqueness on the ID so two
concurrent requests can't both apply the change.

If processing takes too long, you can save the event in a durable
queue. Return `202 Accepted` only after the queue confirms receipt. The
consumer must also handle duplicates.

Let unexpected processing failures reach Yii's error handler so the provider
receives a `5xx` response.  Check your provider's retry policy. For example,
GitHub doesn't automatically retry failed deliveries.  See [Redelivering
webhooks] for how to request another attempt.

[Redelivering webhooks]: https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/redelivering-webhooks
