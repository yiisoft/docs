# Using Yii with event loop

For a typical web request, PHP sets up the environment, receives the request, processes it, and sends the response.
Execution then ends and PHP discards the request context. PHP repeats this sequence for each request.
This simplifies development because you rarely need to worry about memory leaks or cleaning up the context.
However, initializing everything for each request takes time and consumes up to 50% of processing resources.

There is an alternative way of running an application. Event loop. The idea is to initialize everything possible at once
and then process a number of requests using it. Such an approach is usually called event loop.

You can use tools such as [FrankenPHP](https://frankenphp.dev/),
[Rapira](https://rapira.rs/), [RoadRunner](https://roadrunner.dev/), and [Swoole](https://www.swoole.com/).

## Event loop implications

Event loop worker basically looks like the following:

```php
initializeContext();
while ($request = getRequest()) {
   $response = process($request);
   emit($response);
}
```

Usually, there are multiple workers processing requests at the same time as with traditional php-fpm.

That means that there's more to consider when developing applications.

### Processing is blocking

A worker processes one request at a time. A long-running task blocks the next request.
As in other PHP applications, use a queue to run such tasks in the background.

### Services and state

All requests that a single worker processes share the same event loop context.
Changes to service state during one request can affect the next request.
This can expose one user's data to another user.

There are two ways of dealing with it. First, you can avoid having state by making services stateless. PHP's `readonly`
keyword may be handy for it. Second, you can reset the services' state at the end of the request processing. 
In this case, a state resetter will help you:

```php
initializeContext();
$resetter = $container->get(\Yiisoft\Di\StateResetter::class);
while ($request = getRequest()) {
   $response = process($request);
   emit($response);
   $resetter->reset(); // We should reset the state of such services on every request.
}
```

## Integrations

- [FrankenPHP](using-yii-with-frankenphp.md)
- [Rapira](using-yii-with-rapira.md)
- [RoadRunner](using-yii-with-roadrunner.md)
- [Swoole](using-yii-with-swoole.md)
