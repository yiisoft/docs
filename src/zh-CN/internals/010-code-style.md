# 010 — 代码风格

Yii3 packages follow [PER Coding Style
3.0](https://www.php-fig.org/per/coding-style/)  with the additional rules
in this document.

## Names

- 仅使用英语。
- Use camelCase notation, including abbreviations (for example,
  `enableIdn`).
- 使用尽可能短但具有解释性的名称。
- 永远不要修剪或缩写名称。
- 对于 [集合](https://en.wikipedia.org/wiki/Collection_(abstract_data_type))
  的类、接口、trait 和变量，使用 `Collection` 后缀。
- 对中间件类使用 `Middleware` 后缀。

## 类型

- 尽可能声明
  [参数和返回类型](https://www.php.net/manual/en/migration70.new-features.php)。
- [为属性使用类型](https://wiki.php.net/rfc/typed_properties_v2)。
- 使用严格类型。尽可能避免混合类型和联合类型，除非是兼容类型，如 `string|Stringable`。

## 注释

Avoid inline comments unless readers can't understand the code without
them.  A good example is a workaround for a bug in a certain PHP version.

方法注释是必要的，除非它没有为方法名称和签名已有的内容添加任何内容。

类注释应描述类的目的。

See [PHPDoc](014-docs.md#phpdoc).

## 格式化

### Line length

The maximum line length is 120 characters.

When a function or method call exceeds the limit, split arguments into
separate lines:

```php
$this->assertSame(
    ['' => ['Value must be no less than 5.']],
    $result->getErrorMessagesIndexedByPath(),
);
```

### 不对齐

You shouldn't align assignments to properties, variables, or constants. The
same applies to PHPDoc tags.  Alignment often makes diffs larger and can
cause merge conflicts.

```php
final class X
{
    const A = 'test';
    const BBB = 'test';
    
    private int $property = 42;
    private int $test = 123;
    
    /**
     * @param int $number Just a number.
     * @param array $options Well... options!
     */
    public function doIt(int $number, array $options): void
    {
        $test = 123;
        $anotherTest = 123;
    }
}
```

### 链式调用

Format chained calls for readability. If a chain exceeds the 120-character
line limit, put each call on a new line.

```php
$object
    ->withName('test')
    ->withValue(87)
    ->withStatus(Status::NEW)
    ->withAuthor($author)
    ->withDeadline($deadline);
```

You can write a short chain on a single line.

```php
$object = $object->withName('test');
```

## 字符串

- 当不涉及变量时，使用 `'Hello!'`
- 要将变量放入字符串，首选 `"Hello, $username!"`

## 类和接口

### 默认为 final

类默认应该是 `final` 的。

### 默认为 private

Constants, properties, and methods should be private by default.

### 组合优于继承

Prefer [composition to inheritance](../guide/concept/di-container.md).

### 属性、常量和方法顺序

顺序应该如下：

- 常量
- 属性
- 方法

Within each category, sort items by visibility.

- public
- protected
- private

### 抽象类

You *shouldn't* use `Abstract` as a prefix or suffix for abstract class
names.

#### 不可变方法

不可变方法约定如下：

```php
public function withName(string $name): self
{
    $new = clone $this;
    $new->name = $name;
    return $new; 
}
```

1. 克隆对象名称为 `$new`。
2. 返回类型为 `self`。

#### 布尔检查方法

Use the following naming patterns for methods that check whether a condition
holds.

```php
public function isDeleted(): bool;
public function hasName(): bool;
public function canDoIt(): bool;
```

#### 方法中的标志

Avoid boolean flags in methods. A flag can indicate that a method does too
much.  If so, you should split it into two methods.

```php
public function login(bool $refreshPage = true): void;
```

最好是两个方法：

```php
public function login(): void;
public function refreshPage(): void;
```

## 变量

为未使用的变量添加下划线（`_`）前缀。例如：

```php
foreach ($items as $key => $_value) {
    echo $key;
}
```

## 导入

优先导入类和函数，而不是使用完全限定名称：

```php
use Yiisoft\Arrays\ArrayHelper;
use Yiisoft\Validator\DataSetInterface;
use Yiisoft\Validator\HasValidationErrorMessage;
use Yiisoft\Validator\Result;

use function is_iterable;
```

## 其他约定

- [命名空间](004-namespaces.md)
- [异常](007-exceptions.md)
- [接口](008-interfaces.md)
