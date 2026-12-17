# 019 — 视图代码风格

Keep the PHP code in view files simple.  The code must contain the logic
responsible for formatting the data, but not the logic for requesting this
data.

## 文件头部

At the top of the view file, describe the available variables in PHPDoc and
import the classes you need.

```php
<?php

declare(strict_types=1);

/** @var Post $post */
/** @var string $name */

use Yiisoft\Html\Html;
```

## 控制结构

Prefer the alternative syntax for control structures such as `foreach` and
`if`.

```php
<?php foreach ($posts as $post): ?>   
    <h2><?= Html::encode($post->getTitle()) ?></h2>
    <p><?= Html::encode($post->getDescription()) ?></p>
<?php endforeach; ?>
```

## 短标签输出

Prefer the short echo syntax.

```php
<?= Html::encode($name) ?>
```

## 类方法

All class methods you use in view files must be public, even if the class
itself renders the view.
