# 004 — Namespaces

As regras de namespace dos pacotes são as seguintes:

1. Use PascalCase for namespace parts.
2. Use `Yiisoft` as the root vendor namespace.
3. Include the parts of the package name in the namespace.
4. Combine an adjective and the noun it modifies into a single namespace
   part.


Alguns exemplos:

| Package                      | Namespace                   |
|------------------------------|-----------------------------|
| `yiisoft/yii-web`            | `Yiisoft\Yii\Web`           |
| `yiisoft/di`                 | `Yiisoft\Di`                |
| `yiisoft/db-mysql`           | `Yiisoft\Db\Mysql`          |
| `yiisoft/friendly-exception` | `Yiisoft\FriendlyException` |

## Referências

- [Discussão no fórum
  internacional](https://forum.yiiframework.com/t/use-yiisoft-as-a-root-namespace-instead-of-yii-for-yii-3-packages/125734)
