# 004 — 命名空间

包命名空间规则如下：

1. Use PascalCase for namespace parts.
2. Use `Yiisoft` as the root vendor namespace.
3. Include the parts of the package name in the namespace.
4. Combine an adjective and the noun it modifies into a single namespace
   part.


一些示例：

| Package                      | Namespace                   |
|------------------------------|-----------------------------|
| `yiisoft/yii-web`            | `Yiisoft\Yii\Web`           |
| `yiisoft/di`                 | `Yiisoft\Di`                |
| `yiisoft/db-mysql`           | `Yiisoft\Db\Mysql`          |
| `yiisoft/friendly-exception` | `Yiisoft\FriendlyException` |

## 参考资料

- [国际论坛讨论](https://forum.yiiframework.com/t/use-yiisoft-as-a-root-namespace-instead-of-yii-for-yii-3-packages/125734)
