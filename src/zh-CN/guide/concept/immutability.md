# 不可变性

An immutable object's state cannot change after creation.  Instead of
modifying an instance, you create a new instance with the desired changes.
This approach is common for value objects such as Money, IDs, and DTOs. It
helps to avoid accidental side effects: methods cannot silently change
shared state, which makes code easier to reason about.

## 可变对象的陷阱（我们要避免的）

```php
// A shared base query built once and reused:
$base = Post::find()->where(['status' => Post::STATUS_PUBLISHED]);

// Somewhere deep in the code we only need one post:
$one = $base->limit(1)->one(); // mutates the underlying builder (sticky limit!)

// Later we reuse the same $base expecting a full list:
$list = $base->orderBy(['created_at' => SORT_DESC])->all();
// Oops: still limited to 1 because the previous limit(1) modified $base.
```

## 在 PHP 中创建不可变对象

PHP 中没有直接修改实例的方式，但可以使用 clone 创建一个包含所需更改的新实例。这正是 `with*` 方法的作用。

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
// $price is still 1000 USD, $discounted is 800 USD
```

- We mark the class `final` to prevent subclass mutations. Alternatively,
  design for extension carefully.
- 在构造函数和 `with*` 方法中进行验证，确保每个实例始终处于有效状态。

> [!TIP]
> For a simple DTO, you can use the `readonly` keyword in modern PHP and leave properties `public`.
> With `readonly`, you cannot modify the properties after you create the object.

## 使用 clone（以及为何开销低）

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
        // Money is immutable in our example, so a deep clone is not required.
        // If it were mutable, you could do: $this->total = clone $this->total;
    }

    public function withTotal(Money $total): self
    {
        $clone = clone $this;
        $clone->total = $total;
        return $clone;
    }
}
```

## 使用风格

- 一次性构建值对象并传递使用。如需更改，使用返回新实例的 `with*` 方法。
- Prefer scalar or immutable fields inside immutable objects. If a field can
  mutate, isolate it and make a deep copy in `__clone` when needed.

不可变性与 Yii 对可预测、无副作用代码的偏好高度契合，能使服务、缓存和配置更加健壮。
