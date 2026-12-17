# 010 — Code style

Yii3 packages follow [PER Coding Style
3.0](https://www.php-fig.org/per/coding-style/)  with the additional rules
in this document.

## Names

- Use English only.
- Use camelCase notation, including abbreviations (for example,
  `enableIdn`).
- Use the shortest possible, but an explanatory name.
- Never trim or abbreviate a name.
- Postfix classes, interfaces, traits and variables, which is a
  [collection](https://en.wikipedia.org/wiki/Collection_(abstract_data_type)),
  with `Collection`.
- Postfix middleware classes with `Middleware`.

## Types

- Declare [argument and return
  types](https://www.php.net/manual/en/migration70.new-features.php) where
  possible.
- [Use types for properties](https://wiki.php.net/rfc/typed_properties_v2).
- Use strict typing. Avoid mixed and union types where possible except
  compatible types such as `string|Stringable`.

## Comments

Avoid inline comments unless readers can't understand the code without
them.  A good example is a workaround for a bug in a certain PHP version.

Method comment is necessary except it adds nothing to what method name and
signature already has.

Class comment should describe the purpose of the class.

See [PHPDoc](014-docs.md#phpdoc).

## Formatting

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

### No alignment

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

### Chain calls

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

## Strings

- When no variables involved, use `'Hello!'`
- To get variables into string prefer `"Hello, $username!"`

## Classes and interfaces

### Final by default

Classes should be `final` by default.

### Private by default

Constants, properties, and methods should be private by default.

### Composition over inheritance

Prefer [composition to inheritance](../guide/concept/di-container.md).

### Property, constant and method order

Order should be the following:

- Constants
- Properties
- Methods

Within each category, sort items by visibility.

- public
- protected
- private

### Abstract classes

You *shouldn't* use `Abstract` as a prefix or suffix for abstract class
names.

#### Immutable methods

Immutable method convention is the following:

```php
public function withName(string $name): self
{
    $new = clone $this;
    $new->name = $name;
    return $new; 
}
```

1. Cloned object name is `$new`.
2. Return type is `self`.

#### Boolean check methods

Use the following naming patterns for methods that check whether a condition
holds.

```php
public function isDeleted(): bool;
public function hasName(): bool;
public function canDoIt(): bool;
```

#### Flags in methods 

Avoid boolean flags in methods. A flag can indicate that a method does too
much.  If so, you should split it into two methods.

```php
public function login(bool $refreshPage = true): void;
```

It is better to be two methods:

```php
public function login(): void;
public function refreshPage(): void;
```

## Variables

Add an underscore (`_`) prefix for unused variables. For example:

```php
foreach ($items as $key => $_value) {
    echo $key;
}
```

## Imports

Prefer importing classes and functions to using fully qualified names:

```php
use Yiisoft\Arrays\ArrayHelper;
use Yiisoft\Validator\DataSetInterface;
use Yiisoft\Validator\HasValidationErrorMessage;
use Yiisoft\Validator\Result;

use function is_iterable;
```

## Additional conventions

- [Namespaces](004-namespaces.md)
- [Exceptions](007-exceptions.md)
- [Interfaces](008-interfaces.md)
