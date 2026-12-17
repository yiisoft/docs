# Imutabilidade

An immutable object's state cannot change after creation.  Instead of
modifying an instance, you create a new instance with the desired changes.
This approach is common for value objects such as Money, IDs, and DTOs. It
helps to avoid accidental side effects: methods cannot silently change
shared state, which makes code easier to reason about.

## Armadilhas da mutabilidade (o que evitamos)

```php
// Uma query base compartilhada, montada uma vez e reutilizada:
$base = Post::find()->where(['status' => Post::STATUS_PUBLISHED]);

// Em algum lugar profundo do código, precisamos de um só post:
$one = $base->limit(1)->one(); // altera o builder subjacente (o limit fica grudado!)

// Depois reutilizamos o mesmo $base esperando a lista completa:
$list = $base->orderBy(['created_at' => SORT_DESC])->all();
// Ops: continua limitado a 1, porque o limit(1) anterior modificou $base.
```

## Criando um objeto imutável em PHP

Não há como modificar uma instância diretamente, mas você pode usar clone
para criar uma nova instância com as mudanças desejadas.  É isso que os
métodos `with*` fazem.

```php
final class Money
{
    public function __construct(
        private int $amount,
        private string $currency,
    ) {
        $this->validateAmount($amount);
        $this->validateCurrency($currency);
    }
    
    private function validateAmount(string $amount) 
    {
     if ($amount < 0) {
            throw new InvalidArgumentException('Amount must be positive.');
        }
    }
    
    private function validateCurrency(string $currency)
    {
        if (!in_array($currency, ['USD', 'EUR'])) {
            throw new InvalidArgumentException('Invalid currency. Only USD and EUR are supported.');
        }
    } 

    public function withAmount(int $amount): self
    {
        $this->validateAmount($amount);
    
        if ($amount === $this->amount) {
            return $this;
        }
    
        $clone = clone $this;
        $clone->amount = $amount;
        return $clone;
    }
    
    public function withCurrency(string $currency): self
    {
        $this->validateCurrency($currency);
    
        if ($currency === $this->currency) {
            return $this;
        }
    
        $clone = clone $this;
        $clone->currency = $currency;
        return $clone;
    }
    
    public function amount(): int 
    {
        return $this->amount;
    }
    
    public function currency(): string 
    {
        return $this->currency;
    }

    public function add(self $money): self
    {
        if ($money->currency !== $this->currency) {
            throw new InvalidArgumentException('Currency mismatch. Cannot add money of different currency.');
        }
        return $this->withAmount($this->amount + $money->amount);
    }
}

$price = new Money(1000, 'USD');
$discounted = $price->withAmount(800);
// $price continua 1000 USD, $discounted é 800 USD
```

- We mark the class `final` to prevent subclass mutations. Alternatively,
  design for extension carefully.
- Valide no construtor e nos métodos `with*`, para que toda instância seja
  sempre válida.

> [!TIP]
> For a simple DTO, you can use the `readonly` keyword in modern PHP and leave properties `public`.
> With `readonly`, you cannot modify the properties after you create the object.

## Usando clone (e por que é barato)

In PHP, `clone` makes a shallow copy of an object. A shallow copy is
sufficient for immutable value objects that contain only scalars or other
immutable objects. In modern PHP, cloning small value objects takes little
time and memory.

If you also need to copy mutable objects inside your object, implement
`__clone` to deep-clone them.

```php
final class Order
{
    public function __construct(
        private Money $total
    ) {}
    
    public function total(): Money 
    {
        return $this->total;
    }

    public function __clone(): void
    {
        // Money é imutável no nosso exemplo, então a clonagem profunda não é necessária.
        // Se fosse mutável, você poderia fazer: $this->total = clone $this->total;
    }

    public function withTotal(Money $total): self
    {
        $clone = clone $this;
        $clone->total = $total;
        return $clone;
    }
}
```

## Estilo de uso

- Crie um value object uma vez e passe-o adiante. Se precisar de uma
  mudança, use um método `with*` que retorna uma nova instância.
- Prefer scalar or immutable fields inside immutable objects. If a field can
  mutate, isolate it and make a deep copy in `__clone` when needed.

A imutabilidade combina bem com a preferência do Yii por código previsível e
sem efeitos colaterais, e torna serviços, cache e configuração mais
robustos.
