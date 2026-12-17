# 019 — Estilo de código das views

Keep the PHP code in view files simple.  The code must contain the logic
responsible for formatting the data, but not the logic for requesting this
data.

## Cabeçalho

At the top of the view file, describe the available variables in PHPDoc and
import the classes you need.

```php
<?php

declare(strict_types=1);

/** @var Post $post */
/** @var string $name */

use Yiisoft\Html\Html;
```

## Estruturas de controle

Prefer the alternative syntax for control structures such as `foreach` and
`if`.

```php
<?php foreach ($posts as $post): ?>   
    <h2><?= Html::encode($post->getTitle()) ?></h2>
    <p><?= Html::encode($post->getDescription()) ?></p>
<?php endforeach; ?>
```

## Short echo

Prefer the short echo syntax.

```php
<?= Html::encode($name) ?>
```

## Métodos de classe

All class methods you use in view files must be public, even if the class
itself renders the view.
