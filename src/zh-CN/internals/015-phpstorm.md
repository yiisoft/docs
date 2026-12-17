# 015 — PhpStorm 元数据和属性

## PhpStorm 元数据

[PhpStorm
元数据](https://www.jetbrains.com/help/phpstorm/ide-advanced-metadata.html) 帮助
IDE 在常规类型和 PHPDoc 标签无法提供帮助的情况下更好地理解代码。

我们对元数据使用以下编码风格。

### 元数据位置

- Put metadata in the `/.phpstorm.meta.php` directory.
- Split the configuration into files. Name each file after the class it
  configures.

> [!NOTE]
> PhpStorm 目前还不支持子目录。

### 常量

Name each constant dictionary `{Class FQN}::{Group name}`. Keep the group
name short and write it in capital letters.  Use underscore as a word
separator that's `\Yiisoft\Http\Status::STATUSES`. For example:

```php
expectedReturnValues(
  \Psr\Http\Message\RequestInterface::getMethod(),
  argumentsSet('\Yiisoft\Http\Method::METHODS'),
);

registerArgumentsSet(
  '\Yiisoft\Http\Method::METHODS',
  \Yiisoft\Http\Method::GET,
  \Yiisoft\Http\Method::POST,
  \Yiisoft\Http\Method::PUT,
  \Yiisoft\Http\Method::DELETE,
  \Yiisoft\Http\Method::PATCH,
  \Yiisoft\Http\Method::HEAD,
  \Yiisoft\Http\Method::OPTIONS,
);
```

## PhpStorm 属性

You CAN use [PhpStorm
attributes](https://github.com/JetBrains/phpstorm-attributes) in your code.
If you do, you MUST add `jetbrains/phpstorm-attributes` as a development
dependency.

```shell
composer require --dev jetbrains/phpstorm-attributes
```

### 与 ComposerRequireChecker 一起使用

当在同一个包中也使用
[ComposerRequireChecker](https://github.com/maglnet/ComposerRequireChecker)
时，将涉及的属性类名添加到配置的白名单中。例如：

```json
{
    "symbol-whitelist": [
        "JetBrains\\PhpStorm\\ExpectedValues",
        "JetBrains\\PhpStorm\\Pure"
    ]
}
```
