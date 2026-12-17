# 数据库迁移

Your database schema evolves with your application. During development, you
might need a new table.  After deployment to production, you might need an
index to speed up queries.  Schema changes often require source code
changes. Yii lets you track database changes as *database migrations* and
keep them under version control with the source code.

For example, two developers can share database changes through version
control.

1. Tim creates a migration. For example, it might add a table or change a
   column definition.
2. Tim commits the migration to a version control system such as Git or
   Mercurial.
3. Doug 从源代码控制系统更新他的仓库，获取新的迁移。
4. Doug 将迁移应用到他的本地开发数据库，从而将数据库同步以反映 Tim 所做的更改。

以下步骤展示了如何将带有数据库迁移的新版本部署到生产环境：

1. Scott 为包含一些新数据库迁移的项目仓库创建一个发布标签。
2. Scott 将生产服务器上的源代码更新到该发布标签。
3. Scott 将所有累积的数据库迁移应用到生产数据库。

```mermaid
sequenceDiagram
    participant Tim
    participant VCS as Source control
    participant Doug
    participant LocalDB as Local development database
    participant Scott
    participant ProdServer as Production server
    participant ProdDB as Production database

    Tim->>Tim: Creates a new migration
    Tim->>VCS: Commits the new migration
    Doug->>VCS: Updates his repository and receives the new migration
    Doug->>LocalDB: Applies the migration locally

    Scott->>VCS: Creates a release tag with new migrations
    Scott->>ProdServer: Updates source code to the release tag
    Scott->>ProdDB: Applies accumulated migrations
```

Yii 提供了一套迁移命令行工具，允许您：

* 创建新迁移；
* 应用迁移；
* 回滚迁移；
* 重新应用迁移；
* 显示迁移历史和状态。

所有这些工具都可以通过命令 `yii migrate` 访问。在本节中，我们将详细描述如何使用这些工具完成各种任务。

> [!TIP]
> Migrations can change the schema, adapt existing data to the new schema, create an RBAC hierarchy, or clear the cache.

> [!NOTE]
> Active Record or entity classes may already contain the logic you need to update data in a migration.
> However, application logic changes over time, while existing migrations must stay the same.
> Changes to those classes could break older migrations. Keep migration code independent of application logic.

## 初始配置

要使用迁移，请安装 [yiisoft/db-migration](https://github.com/yiisoft/db-migration/)
包：

```shell
make composer require yiisoft/db-migration
```

在项目根目录中创建一个用于存储迁移的目录 `src/Migration`。

将以下配置添加到 `config/common/params.php`：

```php
'yiisoft/db-migration' => [
    'newMigrationNamespace' => 'App\\Migration',
    'sourceNamespaces' => ['App\\Migration'],
],
```

If you want to place migrations elsewhere, you can define the path in
`newMigrationPath`. If migrations come from multiple sources, such as
external modules, use `sourcePaths` to specify them.

您还需要配置数据库连接。有关为 PostgreSQL 配置的示例，请参阅 [使用数据库](../start/databases.md)。

## 创建迁移

要创建一个新的空迁移，请运行以下命令：

```sh
make shell
./yii migrate:create <name>
```

必填的 `name` 参数对新迁移进行简短描述。例如，如果迁移是关于创建一张名为 *news* 的新表，您可以使用名称
`create_news_table` 并运行以下命令：

```
make shell
./yii migrate:create create_news_table
```


> [!NOTE]
> Yii uses the `name` argument in the generated migration class name.
> Use only letters, digits, and underscores in this argument.

上述命令将创建一个名为 `src/Migration/M251225221906CreateNewsTable.php` 的新 PHP
类文件。该文件包含以下代码，主要声明了一个带有骨架代码的迁移类：

```php
<?php

declare(strict_types=1);

namespace App\Migration;

use Yiisoft\Db\Migration\MigrationBuilder;
use Yiisoft\Db\Migration\RevertibleMigrationInterface;

final class M251225221906CreateNewsTable implements RevertibleMigrationInterface
{
    public function up(MigrationBuilder $b): void
    {
        // TODO: Implement the logic to apply the migration.
    }

    public function down(MigrationBuilder $b): void
    {
        // TODO: Implement the logic to revert the migration.
    }
}
```

In the migration class, put the code that changes the database structure in
`up()`.  You can also implement `down()` to undo the changes that `up()`
makes.  Yii calls `up()` when you upgrade the database with this migration
and `down()` when you downgrade it.  The following code shows how you may
implement the migration class to create a `news` table:

```php
<?php

declare(strict_types=1);

namespace App\Migration;

use Yiisoft\Db\Migration\MigrationBuilder;
use Yiisoft\Db\Migration\RevertibleMigrationInterface;

final class M251225221906CreateNewsTable implements RevertibleMigrationInterface
{
    public function up(MigrationBuilder $b): void
    {
        $cb = $b->columnBuilder();

        $b->createTable('news', [
            'id' => $cb::uuidPrimaryKey(),
            'title' => $cb::string()->notNull(),
            'content' => $cb::text(),
        ]);
    }

    public function down(MigrationBuilder $b): void
    {
        $b->dropTable('news');
    }
}
```

Migration builder `$b` in the above manages database schema while the column
builder `$cb` manages column types. Both support *abstract types*. When you
apply a migration, Yii translates each abstract type into the corresponding
physical type for that database and generates the SQL to define it.

迁移构建器中可用的方法属于以下类型：

- 原始查询
  - getDb — 获取数据库连接实例。
  - execute — 执行原始 SQL 查询。
- 数据
  - insert / update / delete
  - batchInsert
  - upsert
- 表和视图
  - createTable / renameTable / dropTable
  - truncateTable
  - addCommentOnTable / dropCommentFromTable
  - createView / dropView
- 列
  - addColumn / renameColumn / alterColumn / dropColumn
  - addCommentOnColumn / dropCommentFromColumn
- 键和索引
  - addPrimaryKey / dropPrimaryKey
  - addForeignKey / dropForeignKey
  - createIndex / dropIndex

Use `columnBuilder()` to get a column builder, as in the preceding example.
The builder provides static methods for defining different column types.

- 主键
    - primaryKey
    - smallPrimaryKey
    - bigPrimaryKey
    - uuidPrimaryKey
- 布尔值
  - boolean
- 数字
  - bit
  - tinyint
  - smallint
  - integer
  - bigint
  - flat
  - double
  - decimal
- 字符串
  - char
  - string
  - text
- 日期和时间
  - timestamp
  - datetime
  - datetimeWithTimezone
  - time
  - timeWithTimezone
  - date
- 特殊类型
  - money
  - binary
  - uuid
  - array
  - structured
  - json
- enum

Each of these methods creates a base type. You can adjust it with additional
methods.

- null / notNull
- defaultValue
- unique
- scale / size / unsigned
- primaryKey / autoIncrement
- check
- comment
- computed
- extra
- reference

### 不可逆迁移

并非所有迁移都是可逆的。例如，如果 `up()` 方法删除了一行数据，您可能无法在 `down()` 方法中恢复该行。有时，您可能懒得实现
`down()`，因为回滚数据库迁移并不常见。在这种情况下，您应该实现只有 `up()` 的
`Yiisoft\Db\Migration\MigrationInterface`。


### 事务性迁移

To maintain database integrity and consistency, each complex migration
should succeed or fail as a whole.  To have Yii automatically wrap the
migration's database operations in a transaction, add
`TransactionalMigrationInterface` to the list of interfaces your migration
class declares with `implements`.

If any operation in `up()` or `down()` fails, the transaction automatically
rolls back all previous operations in that migration.

> Note: Not all DBMS support transactions. Some queries cannot run inside a transaction. For examples,
please refer to [implicit commit](https://dev.mysql.com/doc/refman/5.7/en/implicit-commit.html).

## 生成迁移

The command can generate part of the migration code for you.

```shell
make shell
./yii migrate:create -- my_first_table --command=table --fields=name,example --table-comment=my_first_table
```

这将生成以下内容：

```php
<?php

declare(strict_types=1);

namespace App\Migration;

use Yiisoft\Db\Migration\MigrationBuilder;
use Yiisoft\Db\Migration\RevertibleMigrationInterface;
use Yiisoft\Db\Migration\TransactionalMigrationInterface;

/**
 * Handles the creation of table `my_first_table`.
 */
final class M251227095006CreateMyFirstTableTable implements RevertibleMigrationInterface, TransactionalMigrationInterface
{
    public function up(MigrationBuilder $b): void
    {
        $columnBuilder = $b->columnBuilder();

        $b->createTable('my_first_table', [
            'id' => $columnBuilder::primaryKey(),
            'name',
            'example',
        ]);

        $b->addCommentOnTable('my_first_table', 'my_first_table');
    }

    public function down(MigrationBuilder $b): void
    {
        $b->dropTable('my_first_table');
    }
}
```

可用的命令有：

- create — 空迁移。
- table - Create a table. Use `--fields` to list the fields. You can also
  specify their types, for example,
  `id:primaryKey,name:string:defaultValue("Alex"),user_id:integer:foreignKey,category_id2:integer:foreignKey(category
  id2)`.
- dropTable — 删除一张表。
- addColumn — 添加一列。
- dropColumn — 删除一列。
- junction — 创建关联表。使用 `--and` 指定第二张表。

## 应用迁移

要将数据库升级到最新结构，应使用以下命令应用所有可用的新迁移：

```
./yii migrate:up
```

This command lists pending migrations. If you confirm, it calls `up()` on
each new migration class in timestamp order.  If a migration fails, the
command stops without applying the remaining migrations.

After each successful migration, the command inserts a row into the
`migration` table.  The migration tool uses these records to distinguish
completed migrations from pending ones.

有时，您可能只想应用一个或几个新迁移，而不是所有可用的迁移。您可以在运行命令时指定要应用的迁移数量来实现此目的。例如，以下命令将尝试应用接下来的三个可用迁移：

```
./yii migrate:up --limit=3
```

## Reverting Migrations

To undo one or more migrations that you previously applied, run the
following command.

```
./yii migrate:down            # revert the most recently applied migration
./yii migrate:down --limit=3  # revert the most 3 recently applied migrations
./yii migrate:down --all      # revert all migrations
```

> 注意：并非所有迁移都是可逆的。尝试回滚此类迁移将导致错误并停止
整个回滚过程。


## Redoing Migrations

To redo migrations, use the following command. It first reverts the
specified migrations and then applies them again.

```
./yii migrate:redo            # redo the last applied migration
./yii migrate:redo --limit=3  # redo the last 3 applied migrations
./yii migrate:redo --all      # redo all migrations
```

> 注意：如果迁移不可逆，您将无法重做它。

## Listing Migrations

Use the following commands to list the migrations you have applied and those
still pending.

```
./yii migrate/history            # showing the last 10 applied migrations
./yii migrate:history --limit=5  # showing the last 5 applied migrations
./yii migrate:history --all      # showing all applied migrations

./yii migrate:new                # showing the first 10 new migrations
./yii migrate:new --limit=5      # showing the first 5 new migrations
./yii migrate:new --all          # showing all new migrations
```

### Upgrading from Yii2

Migrations in Yii2 and the
[yiisoft/db-migration](https://github.com/yiisoft/db-migration/) package are
not compatible, and the `migration` table is also not compatible.

One possible solution is to use structure dumps and rename the old
`migration` table. The first time you run migrations, Yii creates a new
`migration` table with new fields. The new `migration` component applies all
subsequent schema changes and records them in the new migration table.
