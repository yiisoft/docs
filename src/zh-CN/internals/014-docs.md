# 014 — 文档

文档是 Yii 最重要的部分之一。

## 包文档

包的文档可以在 `README.md` 中，也可以在 `docs/{language}/{type}` 中，其中 `{language}`
是语言代码，`{type}` 可以是“guide”、“cookbook”或其他内容。通常，如果包的使用或配置不简单，或者需要翻译，就会有 `docs`。

以下是创建 `docs` 的一些指标：

1. 需要翻译。
2. 存在许多主题。每个主题本身都很大。

如果 readme 的总长度少于约 200 行，则可以将文档保留在 readme 中。

## 权威指南

权威指南
[yiisoft/docs/guide](https://github.com/yiisoft/docs/tree/master/src/guide)
旨在涵盖作为整个框架的包的使用。与包文档不同，它不专注于单个包，而是涵盖某些用例。

指南应遵循 [Microsoft
风格指南](https://learn.microsoft.com/en-us/style-guide/welcome/)。

### 翻译

See [Translation](025-translation.md) for instructions on translating the
guide, cookbook, and internals.

## 块

块采用 [GitHub Alerts
格式](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts)：

```
> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```

## PHPDoc

Do not add PHPDoc that merely repeats what it describes. Here is a bad
example.

```php
use Psr\Log\LoggerInterface;

/**
 * MyService class
 */
final class MyService extends MyServiceBase
{
    /**
     * @var LoggerInterface logger 
     */
    private LoggerInterface $logger;

    /**
     * MyService constructor.
     * @param LoggerInterface $logger
     */
    public function __construct(LoggerInterface $logger)
    {
        $this->logger = $logger;
    }

    /**
     * @inheritDoc
     */
    public function doit(): bool
    {
        return parent::doit();    
    }
}
```

PHPDoc（如果存在）应描述其添加的元素的目的。

Skip default values in PHPDoc when PHP already shows them in a parameter
default, promoted property default, or property initializer. The declaration
is the source of truth, and repeating the value in text can become outdated
after code changes.

错误代码示例：

```php
/**
 * @param bool $skipOnEmpty Whether to skip validation when the value is empty. Defaults to true.
 */
public function __construct(
    private bool $skipOnEmpty = true,
) {
}
```

有效代码示例：

```php
/**
 * @param bool $skipOnEmpty Whether to skip validation when the value is empty.
 */
public function __construct(
    private bool $skipOnEmpty = true,
) {
}
```

`@see` 标签必须明确引用类方法、属性和常量。这对于在 IDE 中正确显示链接以及在 API 文档中正确显示链接是必要的。

错误代码示例：

```php
/**
 * @see SOME_CONST
 * @see $prop
 * @see doSomething()
 */
final class Example
{
    public const SOME_CONST = '';
    public int $prop;
    public function doSomething(): void {}
}
```

有效代码示例：

```php
/**
 * @see Example::SOME_CONST
 * @see Example::$prop
 * @see Example::doSomething()
 */
final class Example
{
    public const SOME_CONST = '';
    public int $prop;
    public function doSomething(): void {}
}
```

## Readme 检查清单

Put the readme for each package in `README.md` and include the following
items.

- [ ] Logo.
- [ ] 包的简短描述。它做什么？
- [ ] 质量徽章（构建、代码覆盖率）。
- [ ] 截图（如果适用）。
- [ ] 要求。
- [ ] 安装。通常是 `composer require`。
- [ ] Getting started. Show one or two common usage examples.
- [ ] 配置。
- [ ] 贡献。它应该包含指南的链接。
- [ ] 运行测试。
- [ ] 许可证。
