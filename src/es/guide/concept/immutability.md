# Inmutabilidad

An immutable object's state cannot change after creation.  Instead of
modifying an instance, you create a new instance with the desired changes.
This approach is common for value objects such as Money, IDs, and DTOs. It
helps to avoid accidental side effects: methods cannot silently change
shared state, which makes code easier to reason about.

## Problemas de la mutabilidad (lo que evitamos)

```php
// Una consulta base compartida que se construye una vez y se reutiliza:
$base = Post::find()->where(['status' => Post::STATUS_PUBLISHED]);

// En algún lugar profundo del código solo necesitamos un post:
$one = $base->limit(1)->one(); // modifica el query builder subyacente (¡el límite se queda pegado!)

// Más tarde reutilizamos el mismo $base esperando una lista completa:
$list = $base->orderBy(['created_at' => SORT_DESC])->all();
// Vaya: sigue limitado a 1 porque el limit(1) anterior modificó $base.
```

## Crear un objeto inmutable en PHP

No hay una forma directa de modificar una instancia, pero puedes usar clone
para crear una nueva instancia con los cambios deseados. Eso es lo que hacen
los métodos `with*`.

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
// $price sigue siendo 1000 USD y $discounted es 800 USD
```

- We mark the class `final` to prevent subclass mutations. Alternatively,
  design for extension carefully.
- Valida en el constructor y en los métodos `with*` para que todas las
  instancias sean siempre válidas.

> [!TIP]
> For a simple DTO, you can use the `readonly` keyword in modern PHP and leave properties `public`.
> With `readonly`, you cannot modify the properties after you create the object.

## Usar clone (y por qué es barato)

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
        // En nuestro ejemplo, Money es inmutable, así que no hace falta una clonación profunda.
        // Si fuera mutable, podrías hacer: $this->total = clone $this->total;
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

- Construye un objeto de valor una vez y pásalo de un lado a otro. Si
  necesitas un cambio, usa un método `with*` que devuelva una nueva
  instancia.
- Prefer scalar or immutable fields inside immutable objects. If a field can
  mutate, isolate it and make a deep copy in `__clone` when needed.

La inmutabilidad encaja bien con la preferencia de Yii por un código
predecible y sin efectos secundarios, y hace que los servicios, la caché y
la configuración sean más robustos.
