# 在事件循环中使用 Yii

For a typical web request, PHP sets up the environment, receives the
request, processes it, and sends the response.  Execution then ends and PHP
discards the request context. PHP repeats this sequence for each request.
This simplifies development because you rarely need to worry about memory
leaks or cleaning up the context.  However, initializing everything for each
request takes time and consumes up to 50% of processing resources.

还有一种运行应用程序的方式——事件循环。其思路是一次性初始化所有可初始化的内容，然后利用它来处理多个请求。这种方式通常被称为事件循环。

You can use tools such as [FrankenPHP](https://frankenphp.dev/),
[Rapira](https://rapira.rs/), [RoadRunner](https://roadrunner.dev/), and
[Swoole](https://www.swoole.com/).

## 事件循环的影响

事件循环的 worker 基本结构如下：

```php
initializeContext();
while ($request = getRequest()) {
   $response = process($request);
   emit($response);
}
```

通常会有多个 worker 同时处理请求，与传统的 php-fpm 方式类似。

这意味着在开发应用程序时需要考虑更多因素。

### 处理是阻塞的

A worker processes one request at a time. A long-running task blocks the
next request.  As in other PHP applications, use a queue to run such tasks
in the background.

### 服务与状态

All requests that a single worker processes share the same event loop
context.  Changes to service state during one request can affect the next
request.  This can expose one user's data to another user.

You can prevent this by keeping services stateless. The `readonly` keyword
in PHP can help with this.  If your services need to keep state, use a state
resetter to clear it at the end of each request.

```php
initializeContext();
$resetter = $container->get(\Yiisoft\Di\StateResetter::class);
while ($request = getRequest()) {
   $response = process($request);
   emit($response);
   $resetter->reset(); // We should reset the state of such services on every request.
}
```

## 集成

- [FrankenPHP](using-yii-with-frankenphp.md)
- [Rapira](using-yii-with-rapira.md)
- [RoadRunner](using-yii-with-roadrunner.md)
- [Swoole](using-yii-with-swoole.md)
