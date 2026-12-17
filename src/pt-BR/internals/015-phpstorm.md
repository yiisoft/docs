# 015 — Metadados e atributos do PhpStorm

## Metadados do PhpStorm

Os [metadados do
PhpStorm](https://www.jetbrains.com/help/phpstorm/ide-advanced-metadata.html)
ajudam a IDE a entender melhor o código nos casos em que os tipos comuns e
as tags PHPDoc não ajudam.

Usamos o seguinte conjunto de convenções de estilo para os metadados.

### Localização dos metadados

- Put metadata in the `/.phpstorm.meta.php` directory.
- Split the configuration into files. Name each file after the class it
  configures.

> [!NOTE]
> O PhpStorm ainda não suporta subdiretórios.

### Constantes 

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

## Atributos do PhpStorm

You CAN use [PhpStorm
attributes](https://github.com/JetBrains/phpstorm-attributes) in your code.
If you do, you MUST add `jetbrains/phpstorm-attributes` as a development
dependency.

```shell
composer require --dev jetbrains/phpstorm-attributes
```

### Usando com o ComposerRequireChecker

Quando o
[ComposerRequireChecker](https://github.com/maglnet/ComposerRequireChecker)
também é usado no mesmo pacote, adicione os nomes das classes dos atributos
envolvidos à whitelist na configuração. Por exemplo:

```json
{
    "symbol-whitelist": [
        "JetBrains\\PhpStorm\\ExpectedValues",
        "JetBrains\\PhpStorm\\Pure"
    ]
}
```
