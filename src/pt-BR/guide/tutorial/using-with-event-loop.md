# Usando o Yii com event loop

For a typical web request, PHP sets up the environment, receives the
request, processes it, and sends the response.  Execution then ends and PHP
discards the request context. PHP repeats this sequence for each request.
This simplifies development because you rarely need to worry about memory
leaks or cleaning up the context.  However, initializing everything for each
request takes time and consumes up to 50% of processing resources.

Existe outra forma de rodar uma aplicação: o event loop. A ideia é
inicializar tudo o que for possível uma única vez e depois processar várias
requisições usando esse contexto. Essa abordagem costuma ser chamada de
event loop.

You can use tools such as [FrankenPHP](https://frankenphp.dev/),
[Rapira](https://rapira.rs/), [RoadRunner](https://roadrunner.dev/), and
[Swoole](https://www.swoole.com/).

## Implicações do event loop

Um worker de event loop basicamente tem esta cara:

```php
initializeContext();
while ($request = getRequest()) {
   $response = process($request);
   emit($response);
}
```

Normalmente, há vários workers processando requisições ao mesmo tempo, como
no php-fpm tradicional.

Isso significa que há mais coisas a considerar ao desenvolver aplicações.

### O processamento é bloqueante

A worker processes one request at a time. A long-running task blocks the
next request.  As in other PHP applications, use a queue to run such tasks
in the background.

### Serviços e estado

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
   $resetter->reset(); // Precisamos redefinir o estado desses serviços a cada requisição.
}
```

## Integrações

- [FrankenPHP](using-yii-with-frankenphp.md)
- [Rapira](using-yii-with-rapira.md)
- [RoadRunner](using-yii-with-roadrunner.md)
- [Swoole](using-yii-with-swoole.md)
