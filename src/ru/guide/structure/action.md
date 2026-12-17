# Действия

In a web application, the router matches the request URL to one of the
configured routes.  You can attach middleware to each route to produce a
response from the request.  Middleware can pass the request along a chain to
the next middleware.  We call the middleware that actually handles the
request an action.

There are multiple ways to describe an action. The simplest one is using a
closure:

```php
use \Psr\Http\Message\ServerRequestInterface;
use \Psr\Http\Message\ResponseInterface;
use Yiisoft\Router\Route;

Route::get('/')->action(function (ServerRequestInterface $request) use ($responseFactory): ResponseInterface {
    $response = $responseFactory->createResponse();
    $response->getBody()->write('You are at homepage.');
    return $response;
});
```

A closure works well for simple requests. For more complex logic that
requires dependencies, consider moving the handler to a class method. You
can use callback middleware for this.

```php
use Yiisoft\Router\Route;

Route::get('/')->action(FrontPageAction::class),
```

The class itself would be like:

```php
use \Psr\Http\Message\ServerRequestInterface;
use \Psr\Http\Message\ResponseInterface;

final readonly class FrontPageAction
{
    public function __invoke(ServerRequestInterface $request): ResponseInterface
    {
        // build response for a front page    
    }
}
```

For many cases, it makes sense to group handling for many routes into a
single class:


```php
use Yiisoft\Router\Route;

Route::get('/post/index')->action([PostController::class, 'actionIndex']),
Route::get('/post/view/{id:\d+}')->action([PostController::class, 'actionView']),
```

The class itself would look like the following:

```php
use \Psr\Http\Message\ServerRequestInterface;
use \Psr\Http\Message\ResponseInterface;
use Yiisoft\Router\HydratorAttribute\RouteArgument;

final readonly class PostController
{
    public function actionIndex(ServerRequestInterface $request): ResponseInterface
    {
        // render posts list
    }
    
    
    public function actionView(
        ServerRequestInterface $request,
        #[RouteArgument('id')]
        int $id,
    ): ResponseInterface
    {
        // render a single post by $id
    }
}
```

We usually call such a class "controller."

The `{id}` part of the `/post/view/{id:\d+}` route is a named route
parameter. Route parameters are available from
`Yiisoft\Router\CurrentRoute`. To receive one as an action argument, add the
`RouteArgument` attribute to the corresponding parameter. The attribute name
should match the route parameter name.

## Autowiring

Both constructors of action-classes and action-methods are automatically getting services from
 the dependency injection container:

```php
use \Psr\Http\Message\ServerRequestInterface;
use \Psr\Http\Message\ResponseInterface;
use Psr\Log\LoggerInterface;

final readonly class PostController
{
    public function __construct(
        private PostRepository $postRepository
    )
    {
    }

    public function actionIndex(ServerRequestInterface $request, LoggerInterface $logger): ResponseInterface
    {
        $logger->debug('Rendering posts list');
        // render posts list
    }
    
    
    public function actionView(ServerRequestInterface $request): ResponseInterface
    {
        // render a single post      
    }
}
```

In this example, Yii automatically injects `PostRepository` through the
constructor, so every action can use it.  Yii injects the logger only into
the `index` action.
