# 010 — Estilo de código

Yii3 packages follow [PER Coding Style
3.0](https://www.php-fig.org/per/coding-style/)  with the additional rules
in this document.

## Nomes

- Use apenas inglês.
- Use camelCase notation, including abbreviations (for example,
  `enableIdn`).
- Use o nome mais curto possível, mas que seja explicativo.
- Nunca corte ou abrevie um nome.
- Adicione o sufixo `Collection` a classes, interfaces, traits e variáveis
  que sejam uma
  [coleção](https://en.wikipedia.org/wiki/Collection_(abstract_data_type)).
- Adicione o sufixo `Middleware` às classes de middleware.

## Tipos

- Declare [tipos de argumento e de
  retorno](https://www.php.net/manual/en/migration70.new-features.php)
  sempre que possível.
- [Use tipos nas
  propriedades](https://wiki.php.net/rfc/typed_properties_v2).
- Use tipagem estrita. Evite tipos mixed e union sempre que possível, exceto
  tipos compatíveis como `string|Stringable`.

## Comentários

Avoid inline comments unless readers can't understand the code without
them.  A good example is a workaround for a bug in a certain PHP version.

O comentário de método é necessário, exceto quando não acrescenta nada ao
que o nome e a assinatura do método já dizem.

O comentário de classe deve descrever o propósito da classe.

Veja [PHPDoc](014-docs.md#phpdoc).

## Formatação

### Tamanho da linha

O tamanho máximo da linha é de 120 caracteres.

Quando uma chamada de função ou método excede o limite, separe os argumentos
em linhas distintas:

```php
$this->assertSame(
    ['' => ['Value must be no less than 5.']],
    $result->getErrorMessagesIndexedByPath(),
);
```

### Sem alinhamento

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

### Chamadas encadeadas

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

- Quando não houver variáveis envolvidas, use `'Hello!'`
- Para inserir variáveis na string, prefira `"Hello, $username!"`

## Classes e interfaces

### Final por padrão

As classes devem ser `final` por padrão.

### Private por padrão

Constants, properties, and methods should be private by default.

### Composição em vez de herança

Prefira [composição a herança](../guide/concept/di-container.md).

### Ordem de propriedades, constantes e métodos

A ordem deve ser a seguinte:

- Constantes
- Propriedades
- Métodos

Within each category, sort items by visibility.

- public
- protected
- private

### Classes abstratas

You *shouldn't* use `Abstract` as a prefix or suffix for abstract class
names.

#### Métodos imutáveis

A convenção para métodos imutáveis é a seguinte:

```php
public function withName(string $name): self
{
    $new = clone $this;
    $new->name = $name;
    return $new; 
}
```

1. O nome do objeto clonado é `$new`.
2. O tipo de retorno é `self`.

#### Métodos de verificação booleana

Use the following naming patterns for methods that check whether a condition
holds.

```php
public function isDeleted(): bool;
public function hasName(): bool;
public function canDoIt(): bool;
```

#### Flags em métodos 

Avoid boolean flags in methods. A flag can indicate that a method does too
much.  If so, you should split it into two methods.

```php
public function login(bool $refreshPage = true): void;
```

É melhor que sejam dois métodos:

```php
public function login(): void;
public function refreshPage(): void;
```

## Variáveis

Adicione o prefixo sublinhado (`_`) em variáveis não usadas. Por exemplo:

```php
foreach ($items as $key => $_value) {
    echo $key;
}
```

## Imports

Prefira importar classes e funções a usar nomes totalmente qualificados:

```php
use Yiisoft\Arrays\ArrayHelper;
use Yiisoft\Validator\DataSetInterface;
use Yiisoft\Validator\HasValidationErrorMessage;
use Yiisoft\Validator\Result;

use function is_iterable;
```

## Convenções adicionais

- [Namespaces](004-namespaces.md)
- [Exceções](007-exceptions.md)
- [Interfaces](008-interfaces.md)
