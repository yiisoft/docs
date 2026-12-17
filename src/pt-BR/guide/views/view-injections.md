# Injeções de view

View injections provide a standard way to pass parameters to the common view
layer of an application.  You can manage which data different views share,
making your code more flexible and reusable.

To use view injections, require the `yiisoft/yii-view-renderer` package.


```sh
composer require yiisoft/yii-view-renderer
```

## Configuração

Na configuração `params.php`:


```php
...
'yiisoft/yii-view' => [
        'injections' => [
            Reference::to(ContentViewInjection::class),
            Reference::to(CsrfViewInjection::class),
            Reference::to(LayoutViewInjection::class),
        ],
    ],
```

## Novas injeções

Comece definindo uma classe que implemente
`Yiisoft\Yii\View\Renderer\CommonParametersInjectionInterface`. Essa classe
fornece os parâmetros que você quer injetar nos templates de view e nos
layouts.

```php
class MyCustomParametersInjection implements Yiisoft\Yii\View\Renderer\CommonParametersInjectionInterface
{
    // As propriedades e os métodos da classe ficam aqui

    public function __construct(UserService $userService)
    {
        $this->userService = $userService;
    }

    public function getCommonParameters(): array
    {
        return [
            'siteName' => 'My Awesome Site',
            'currentYear' => date('Y'),
            'user' => $this->userService->getCurrentUser(),
        ];
    }
}
```

Adicione a nova injeção ao `params.php`:

```php
'yiisoft/yii-view' => [
        'injections' => [
            ...,
            Reference::to(MyCustomParametersInjection::class),
        ],
    ],
```

## Usando injeções separadas para layouts diferentes

If your application has multiple layouts, you can create a separate
parameter injection for each one.  You can then tailor each layout's
parameters independently. This makes the application more flexible and
easier to maintain.

Crie a sua ViewInjection personalizada para um layout específico:

```php
readonly final class CartViewInjection implements CommonParametersInjectionInterface
{
    public function __construct(private Cart $cart)
    {
    }

    public function getCommonParameters(): array
    {
        return [
            'cart' => $this->cart,
        ];
    }
}
```

Adicione a nova injeção ao `params.php` sob o nome de um layout
específico. No exemplo a seguir, é `@layout/cart`:

```php
'yiisoft/yii-view' => [
        'injections' => [
            ...,
            Reference::to(MyCustomParametersInjection::class),
            DynamicReference::to(static function (ContainerInterface $container) {
                $cart = $container
                    ->get(Cart::class);

                return new LayoutSpecificInjections(
                    '@layout/cart', // nome do layout para a injeção

                    new CartViewInjection($cart)
                );
            }),
        ],
    ],
```
