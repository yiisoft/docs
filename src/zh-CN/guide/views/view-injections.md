# 视图注入

View injections provide a standard way to pass parameters to the common view
layer of an application.  You can manage which data different views share,
making your code more flexible and reusable.

To use view injections, require the `yiisoft/yii-view-renderer` package.


```sh
composer require yiisoft/yii-view-renderer
```

## 配置

在配置文件 `params.php` 中：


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

## 新建注入

首先定义一个实现 `Yiisoft\Yii\View\Renderer\CommonParametersInjectionInterface`
接口的类。该类负责提供您希望注入到视图模板和布局中的参数。

```php
class MyCustomParametersInjection implements Yiisoft\Yii\View\Renderer\CommonParametersInjectionInterface
{
    // Class properties and methods will go here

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

将新建的注入类添加到 `params.php`：

```php
'yiisoft/yii-view' => [
        'injections' => [
            ...,
            Reference::to(MyCustomParametersInjection::class),
        ],
    ],
```

## 为不同布局使用独立注入

If your application has multiple layouts, you can create a separate
parameter injection for each one.  You can then tailor each layout's
parameters independently. This makes the application more flexible and
easier to maintain.

为特定布局创建自定义视图注入类：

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

在 `params.php` 中，将新建的注入类添加到指定布局名称下。以下示例中布局名称为 `@layout/cart`：

```php
'yiisoft/yii-view' => [
        'injections' => [
            ...,
            Reference::to(MyCustomParametersInjection::class),
            DynamicReference::to(static function (ContainerInterface $container) {
                $cart = $container
                    ->get(Cart::class);

                return new LayoutSpecificInjections(
                    '@layout/cart', // layout name for injection

                    new CartViewInjection($cart)
                );
            }),
        ],
    ],
```
