# Using Doctrine ORM with Yii3

This recipe stores an author and a profile in SQLite. You'll configure
Doctrine once for both Yii and the Doctrine console, then load an author by
email through a repository.

Start with the [Yii application template](https://github.com/yiisoft/app),
PHP 8.4 or later, the `pdo_sqlite` extension, and a writable `runtime`
directory. Run the following command in the project root.

```shell
composer require "doctrine/orm:^3.6" symfony/cache
```

## Configure the entity manager

Create `config/common/di/doctrine.php`. The template includes this directory
in the shared `di` configuration group, so both web and console applications
can inject `EntityManagerInterface`.

```php
<?php

declare(strict_types=1);

use Doctrine\DBAL\DriverManager;
use Doctrine\ORM\EntityManager;
use Doctrine\ORM\EntityManagerInterface;
use Doctrine\ORM\ORMSetup;

return [
    EntityManagerInterface::class => static function (): EntityManagerInterface {
        $root = dirname(__DIR__, 3);
        $config = ORMSetup::createAttributeMetadataConfig(
            paths: [$root . '/src/Entity'],
            isDevMode: true,
        );
        $config->enableNativeLazyObjects(true);

        $connection = DriverManager::getConnection([
            'driver' => 'pdo_sqlite',
            'path' => $root . '/runtime/authors.sqlite',
        ]);

        return new EntityManager($connection, $config);
    },
];
```

Run `composer yii-config-rebuild` to include the new file in the
configuration merge plan.

Doctrine reads mapping attributes from `src/Entity`. Native lazy objects let
Doctrine load a related entity on demand even when its class is final. This
example uses development mode for local work. For production, disable
development mode and configure a persistent
[cache](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/caching.html).

## Map the entities

Create `src/Entity/Profile.php`. Doctrine assigns the ID when it inserts the
row.

```php
<?php

declare(strict_types=1);

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
final class Profile
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    public function __construct(
        #[ORM\Column]
        public readonly string $displayName,
    ) {}
}
```

Create `src/Entity/Author.php`. The database enforces two constraints. Each
email address can occur only once, and two authors can't share a profile.

```php
<?php

declare(strict_types=1);

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
final class Author
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    public function __construct(
        #[ORM\Column(unique: true)]
        public readonly string $email,
        #[ORM\OneToOne(cascade: ['persist'])]
        #[ORM\JoinColumn(nullable: false, unique: true)]
        public readonly Profile $profile,
    ) {}
}
```

`Author` owns the [one-to-one
association](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/association-mapping.html#one-to-one-unidirectional).
Its table holds the foreign key. With `cascade: ['persist']`, persisting a
new author also persists its new profile.

## Set up the Doctrine console

Doctrine ORM 3 uses a [console entry
script](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/tools.html)
in place of the older `cli-config.php`. Create `doctrine-bootstrap.php` in
the project root for the standalone scripts in this recipe. It loads only
the Doctrine definitions and uses the same database file as Yii.

```php
<?php

declare(strict_types=1);

use Yiisoft\Di\Container;
use Yiisoft\Di\ContainerConfig;

require __DIR__ . '/vendor/autoload.php';

$definitions = require __DIR__ . '/config/common/di/doctrine.php';
return new Container(ContainerConfig::create()->withDefinitions($definitions));
```

Create `doctrine.php` next to it and pass the entity manager to Doctrine's
console runner.

```php
<?php

declare(strict_types=1);

use Doctrine\ORM\EntityManagerInterface;
use Doctrine\ORM\Tools\Console\ConsoleRunner;
use Doctrine\ORM\Tools\Console\EntityManagerProvider\SingleManagerProvider;

$container = require __DIR__ . '/doctrine-bootstrap.php';
$manager = $container->get(EntityManagerInterface::class);
ConsoleRunner::run(new SingleManagerProvider($manager));
```

Create the tables once in an empty development database and check that the
schema matches the mapping.

```shell
php doctrine.php orm:schema-tool:create
php doctrine.php orm:validate-schema
```

Use migrations for subsequent changes to an existing database.

## Save and load an author

Create `src/Repository/AuthorRepository.php`. Yii can resolve this class
through constructor injection.  Doctrine's built-in repository handles the
lookup by the mapped property name.

```php
<?php

declare(strict_types=1);

namespace App\Repository;

use App\Entity\Author;
use Doctrine\ORM\EntityManagerInterface;

final readonly class AuthorRepository
{
    public function __construct(private EntityManagerInterface $manager) {}

    public function add(Author $author): void
    {
        $this->manager->persist($author);
        $this->manager->flush();
    }

    public function findByEmail(string $email): ?Author
    {
        return $this->manager->getRepository(Author::class)->findOneBy(['email' => $email]);
    }
}
```

To try the repository, create `example.php` in the project root.

```php
<?php

declare(strict_types=1);

use App\Entity\Author;
use App\Entity\Profile;
use App\Repository\AuthorRepository;
use Doctrine\ORM\EntityManagerInterface;

$container = require __DIR__ . '/doctrine-bootstrap.php';
$authors = $container->get(AuthorRepository::class);
$email = 'alex@example.com';

if ($authors->findByEmail($email) === null) {
    $authors->add(new Author($email, new Profile('Alex')));
}

$container->get(EntityManagerInterface::class)->clear();
$author = $authors->findByEmail($email);
echo $author->profile->displayName . PHP_EOL;
```

Run `php example.php`. It prints `Alex`. Calling `clear()` detaches the
managed entities so the lookup reads the saved data from SQLite. In a Yii
action, inject `AuthorRepository` directly and let Yii build it for you.
