# Migrations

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
3. Doug atualiza o repositório dele a partir do sistema de controle de
   versão e recebe a nova migration.
4. Doug aplica a migration ao banco de dados local de desenvolvimento,
   sincronizando o banco dele com as mudanças que Tim fez.

E os passos a seguir mostram como fazer o deploy de uma nova release com
migrations para produção:

1. Scott cria uma tag de release no repositório do projeto que contém
   algumas migrations novas.
2. Scott atualiza o código-fonte no servidor de produção para a tag da
   release.
3. Scott aplica todas as migrations acumuladas ao banco de dados de
   produção.

```mermaid
sequenceDiagram
    participant Tim
    participant VCS as Controle de versão
    participant Doug
    participant LocalDB as Banco de dados local de desenvolvimento
    participant Scott
    participant ProdServer as Servidor de produção
    participant ProdDB as Banco de dados de produção

    Tim->>Tim: Cria uma nova migration
    Tim->>VCS: Faz o commit da nova migration
    Doug->>VCS: Atualiza o repositório e recebe a nova migration
    Doug->>LocalDB: Aplica a migration localmente

    Scott->>VCS: Cria uma tag de release com as novas migrations
    Scott->>ProdServer: Atualiza o código-fonte para a tag da release
    Scott->>ProdDB: Aplica as migrations acumuladas
```

O Yii fornece um conjunto de ferramentas de linha de comando para migrations
que permitem:

* criar novas migrations;
* aplicar migrations;
* reverter migrations;
* reaplicar migrations;
* mostrar o histórico e o status das migrations.

Todas essas ferramentas são acessíveis pelo comando `yii migrate`. Nesta
seção, vamos descrever em detalhes como realizar várias tarefas usando essas
ferramentas.

> [!TIP]
> Migrations can change the schema, adapt existing data to the new schema, create an RBAC hierarchy, or clear the cache.

> [!NOTE]
> Active Record or entity classes may already contain the logic you need to update data in a migration.
> However, application logic changes over time, while existing migrations must stay the same.
> Changes to those classes could break older migrations. Keep migration code independent of application logic.

## Configuração inicial

Para usar migrations, instale o pacote
[yiisoft/db-migration](https://github.com/yiisoft/db-migration/):

```shell
make composer require yiisoft/db-migration
```

Crie um diretório `src/Migration` para armazenar as migrations, diretamente
na raiz do projeto.

Adicione a seguinte configuração em `config/common/params.php`:

```php
'yiisoft/db-migration' => [
    'newMigrationNamespace' => 'App\\Migration',
    'sourceNamespaces' => ['App\\Migration'],
],
```

If you want to place migrations elsewhere, you can define the path in
`newMigrationPath`. If migrations come from multiple sources, such as
external modules, use `sourcePaths` to specify them.

Você também precisa de uma conexão com o banco de dados configurada. Veja
[Trabalhando com bancos de dados](../start/databases.md) para um exemplo de
configuração com PostgreSQL.

## Criando uma migration

Para criar uma nova migration vazia, execute o seguinte comando:

```sh
make shell
./yii migrate:create <name>
```

O argumento obrigatório `name` dá uma breve descrição da nova migration. Por
exemplo, se a migration cria uma nova tabela chamada *news*, você pode usar
o nome `create_news_table` e executar o seguinte comando:

```
make shell
./yii migrate:create create_news_table
```


> [!NOTE]
> Yii uses the `name` argument in the generated migration class name.
> Use only letters, digits, and underscores in this argument.

O comando acima cria um novo arquivo de classe PHP chamado
`src/Migration/M251225221906CreateNewsTable.php`.  O arquivo contém o código
a seguir, que basicamente declara uma classe de migration com o esqueleto do
código:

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
        // TODO: Implemente a lógica para aplicar a migration.
    }

    public function down(MigrationBuilder $b): void
    {
        // TODO: Implemente a lógica para reverter a migration.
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

Os métodos disponíveis no migration builder se dividem nos seguintes tipos:

- Consultas SQL puras
  - getDb — para obter a instância da conexão com o banco de dados.
  - execute — para executar uma consulta SQL pura.
- Dados
  - insert / update / delete
  - batchInsert
  - upsert
- Tabelas e views
  - createTable / renameTable / dropTable
  - truncateTable
  - addCommentOnTable / dropCommentFromTable
  - createView / dropView
- Colunas
  - addColumn / renameColumn / alterColumn / dropColumn
  - addCommentOnColumn / dropCommentFromColumn
- Chaves e índices
  - addPrimaryKey / dropPrimaryKey
  - addForeignKey / dropForeignKey
  - createIndex / dropIndex

Use `columnBuilder()` to get a column builder, as in the preceding example.
The builder provides static methods for defining different column types.

- Chaves
    - primaryKey
    - smallPrimaryKey
    - bigPrimaryKey
    - uuidPrimaryKey
- Booleano
  - boolean
- Números
  - bit
  - tinyint
  - smallint
  - integer
  - bigint
  - flat
  - double
  - decimal
- Strings
  - char
  - string
  - text
- Data e hora
  - timestamp
  - datetime
  - datetimeWithTimezone
  - time
  - timeWithTimezone
  - date
- Tipos especiais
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

### Migrations irreversíveis

Nem todas as migrations são reversíveis. Por exemplo, se o método `up()`
apaga uma linha de uma tabela, talvez você não consiga recuperar essa linha
no método `down()`. Às vezes, você pode simplesmente não querer implementar
o `down()`, porque não é muito comum reverter migrations. Nesse caso,
implemente `Yiisoft\Db\Migration\MigrationInterface`, que tem apenas `up()`.


### Migrations transacionais

To maintain database integrity and consistency, each complex migration
should succeed or fail as a whole.  To have Yii automatically wrap the
migration's database operations in a transaction, add
`TransactionalMigrationInterface` to the list of interfaces your migration
class declares with `implements`.

If any operation in `up()` or `down()` fails, the transaction automatically
rolls back all previous operations in that migration.

> Note: Not all DBMS support transactions. Some queries cannot run inside a transaction. For examples,
please refer to [implicit commit](https://dev.mysql.com/doc/refman/5.7/en/implicit-commit.html).

## Gerando uma migration

The command can generate part of the migration code for you.

```shell
make shell
./yii migrate:create -- my_first_table --command=table --fields=name,example --table-comment=my_first_table
```

Isso geraria o seguinte:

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

Os comandos disponíveis são:

- create - migration vazia.
- table - Create a table. Use `--fields` to list the fields. You can also
  specify their types, for example,
  `id:primaryKey,name:string:defaultValue("Alex"),user_id:integer:foreignKey,category_id2:integer:foreignKey(category
  id2)`.
- dropTable - remove uma tabela.
- addColumn - adiciona uma coluna.
- dropColumn - remove uma coluna.
- junction - cria uma tabela de junção. Use `--and` para especificar a
  segunda tabela.

## Aplicando migrations

Para atualizar um banco de dados para a estrutura mais recente, aplique
todas as migrations novas disponíveis com o seguinte comando:

```
./yii migrate:up
```

This command lists pending migrations. If you confirm, it calls `up()` on
each new migration class in timestamp order.  If a migration fails, the
command stops without applying the remaining migrations.

After each successful migration, the command inserts a row into the
`migration` table.  The migration tool uses these records to distinguish
completed migrations from pending ones.

Às vezes, você pode querer aplicar apenas uma ou algumas migrations novas,
em vez de todas as disponíveis.  Você pode fazer isso especificando o número
de migrations que quer aplicar ao executar o comando.  Por exemplo, o
comando a seguir tenta aplicar as próximas três migrations disponíveis:

```
./yii migrate:up --limit=3
```

## Revertendo migrations

To undo one or more migrations that you previously applied, run the
following command.

```
./yii migrate:down            # reverte a migration aplicada mais recentemente
./yii migrate:down --limit=3  # reverte as 3 migrations aplicadas mais recentemente
./yii migrate:down --all      # reverte todas as migrations
```

> Nota: nem todas as migrations são reversíveis. Tentar reverter uma migration assim causa um erro e interrompe
todo o processo de reversão.


## Refazendo migrations

To redo migrations, use the following command. It first reverts the
specified migrations and then applies them again.

```
./yii migrate:redo            # refaz a última migration aplicada
./yii migrate:redo --limit=3  # refaz as 3 últimas migrations aplicadas
./yii migrate:redo --all      # refaz todas as migrations
```

> Nota: se uma migration não for reversível, você não conseguirá refazê-la.

## Listando migrations

Use the following commands to list the migrations you have applied and those
still pending.

```
./yii migrate/history            # mostra as 10 últimas migrations aplicadas
./yii migrate:history --limit=5  # mostra as 5 últimas migrations aplicadas
./yii migrate:history --all      # mostra todas as migrations aplicadas

./yii migrate:new                # mostra as 10 primeiras migrations novas
./yii migrate:new --limit=5      # mostra as 5 primeiras migrations novas
./yii migrate:new --all          # mostra todas as migrations novas
```

### Upgrading from Yii2

Migrations in Yii2 and the
[yiisoft/db-migration](https://github.com/yiisoft/db-migration/) package are
not compatible, and the `migration` table is also not compatible.

One possible solution is to use structure dumps and rename the old
`migration` table. The first time you run migrations, Yii creates a new
`migration` table with new fields. The new `migration` component applies all
subsequent schema changes and records them in the new migration table.
