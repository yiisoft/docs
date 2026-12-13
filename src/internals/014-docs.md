# 014 — Documentation

Documentation is one of the most important parts of Yii.

## Package documentation

Documentation for a package could either be in `README.md` or `docs/{language}/{type}` where `{language}` is
a language code and `{type}` could be "guide," "cookbook" or something else.
Usually `docs` is there if the package usage or configuration isn't trivial or there's a need for translation.

Some indicators that it's time to create `docs`:

1. There is a need for translation.
2. Many topics exist. Each of these is big by itself.

If the total length of readme is less than about 200 lines, it's fine to keep documentation in the readme.

## Definitive guide

The definitive guide, [yiisoft/docs/guide](https://github.com/yiisoft/docs/tree/master/src/guide)
aims at covering usage of packages as a whole framework. Unlike package documentation, it isn't
focused on a single package but is covering certain use-cases.

The guide should follow [Microsoft style guide](https://learn.microsoft.com/en-us/style-guide/welcome/).

### Translation

See [Translation](025-translation.md) for instructions on translating the guide, cookbook, and internals.

## Blocks

Blocks are in the [GitHub Alerts format](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts):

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

PHPDoc mustn't be added if it doesn't add anything to what it describes. The following is a bad example:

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

PHPDoc, if present, should describe the purpose of the element it's added for.

Skip default values in PHPDoc when PHP already shows them in a parameter default, promoted property default, or property
initializer. The declaration is the source of truth, and repeating the value in text can become outdated after code
changes.

Example of incorrect code:

```php
/**
 * @param bool $skipOnEmpty Whether to skip validation when the value is empty. Defaults to true.
 */
public function __construct(
    private bool $skipOnEmpty = true,
) {
}
```

Example of a valid code:

```php
/**
 * @param bool $skipOnEmpty Whether to skip validation when the value is empty.
 */
public function __construct(
    private bool $skipOnEmpty = true,
) {
}
```

The `@see` tags must explicitly refer to class methods, properties, and constants. This is necessary
for the correct display of links in IDEs, as well as for the correct display of links in API documentation.

Example of incorrect code:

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

Example of a valid code:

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

## Readme checklist

Each package readme should be placed into `README.md` and contain the following:

- [ ] Logo.
- [ ] Short description of the package. What does it do?
- [ ] Quality badges (build, code coverage).
- [ ] Screenshot (if applicable).
- [ ] Requirements.
- [ ] Installation. Usually `composer require`.
- [ ] Getting started. One or two common usage examples are demonstrated.
- [ ] Configuration.
- [ ] Contributing. It should contain a link to guidelines.
- [ ] Running tests.
- [ ] License.
