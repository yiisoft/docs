# Migrando da versão 2.0

> If you haven't used Yii2, you can skip this section and get directly to "[getting started](../start/prerequisites.md)"
> section.

Yii3 keeps many Yii ideas, but it is not a drop-in replacement for Yii2. It
uses PHP 8 features, PSR interfaces, dependency injection, explicit package
composition, and a different application template. Use your Yii2 experience
to design a new Yii3 application deliberately instead of trying to reproduce
the old application structure.

Para as aplicações de origem, compare com:

- [yiisoft/yii2-app-basic](https://github.com/yiisoft/yii2-app-basic)
- [yiisoft/yii2-app-advanced](https://github.com/yiisoft/yii2-app-advanced)

Para a estrutura de destino, compare com:

- [yiisoft/app](https://github.com/yiisoft/app)
- [Guia do Yii3](../index.md)

Before starting, [check maintenance policy and end-of-life dates for
Yii2](https://www.yiiframework.com/release-cycle).  Maintaining a mature
Yii2 application can be a valid choice. A Yii3 project is most useful when
you want the new package ecosystem, stricter typing, PSR middleware, and a
more explicit architecture.

## Abordagem recomendada

Use the old application to guide the design of your new Yii3
application. The old project tells you which routes, forms, database tables,
business rules, and user workflows matter. The Yii3 project should decide
again where these responsibilities belong.

Construa em vertical slices:

1. Crie uma nova aplicação Yii3 com `yiisoft/app`.
2. Configure o autoloading do Composer e adicione só o código necessário
   para o slice que você está construindo.
3. Defina a configuração e as rotas antes de escrever as actions.
4. Construa um fluxo de requisição por vez: rota, action, modelo de entrada,
   serviço, persistência, view, assets, testes.
5. Keep the Yii2 application running until you verify each flow in Yii3.

Avoid moving the whole directory tree first. Yii3's defaults are
intentionally different, and a mechanical copy tends to preserve Yii2
service-locator assumptions. Prefer small, reviewed decisions over carrying
old structure forward because it is familiar.

## Prepare the Yii2 application

Useful preparation can happen before the Yii3 application is ready. These
refactorings improve the Yii2 project itself and make the later rewrite less
dependent on hidden framework state:

- Substitua o acesso a `Yii::$app` no código reutilizável por argumentos do
  construtor onde for viável. Se uma refatoração completa para injeção de
  dependência for grande demais, mantenha as chamadas a `Yii::$app` perto de
  controllers e widgets, e passe valores e serviços explicitamente para o
  código de nível mais baixo.
- Introduza repositórios ou serviços de consulta para as leituras do banco
  de dados hoje espalhadas por controllers, views, widgets e métodos do
  Active Record. O Yii3 não exige Active Record para persistência, então uma
  fronteira de repositório dá a você um lugar natural para trocar a
  implementação depois.
- Separe as regras de negócio da infraestrutura do framework. Código de
  domínio que não estende classes do Yii, não lê o estado global da
  aplicação nem renderiza views é muito mais fácil de reutilizar ou
  reescrever.
- Move reusable behavior into Yii2 components or services instead of keeping
  it inside large controllers and Active Record classes. You configure and
  inject services differently in Yii3, but the responsibility boundary is
  similar.
- Adicione testes em torno das rotas e fluxos que você planeja reconstruir
  primeiro. Eles se tornam a especificação executável do slice Yii3.

Por exemplo, em vez de ler os dados do arquivo de posts diretamente em
vários controllers ou widgets, crie um pequeno serviço que descreva a
necessidade da aplicação:

```php
final class PostRepository
{
    public function getArchive(): array
    {
        // ...
    }

    public function getTopForFrontPage(int $limit = 10): array
    {
        // ...
    }
}
```

A implementação no Yii3 ainda pode usar Active Record, ou pode usar
consultas do `yiisoft/db`. O importante é que controllers e views não
precisem mais conhecer esse detalhe.

## O que aprender antes de começar

Vale a pena conhecer algumas escolhas do template de aplicação do Yii3 antes
de começar a mover funcionalidades:

- [Docker](https://www.docker.com/get-started/). O template de aplicação
  padrão do Yii3 inclui configuração do Docker.  Usá-lo dá a cada aplicação
  seu próprio ambiente reproduzível e reduz as diferenças entre o
  desenvolvimento local e a produção.
- [Variáveis de
  ambiente](https://en.wikipedia.org/wiki/Environment_variable). Os
  templates do Yii3 costumam usá-las para configurações específicas de
  ambiente e segredos, especialmente em deploys baseados em Docker. Isso
  segue a mesma ideia da [configuração de aplicações
  12-factor](https://12factor.net/config).
- [Actions](../structure/action.md). O Yii3 não exige herança de
  controller. Uma rota pode apontar para qualquer callable, e o template
  padrão usa classes de action invocáveis.
- [Application structure](../structure/overview.md). Yii3's default
  structure is different from Yii2. The structure is flexible, but start
  with the Yii3 template and change it only when the application needs it.

## Requisitos de PHP

Yii3 application templates require PHP 8.2 or above. As a result,
application code can use language features that were not common in Yii2
applications:

- [Declarações de
  tipo](https://www.php.net/manual/en/functions.arguments.php#functions.arguments.type-declaration)
- [Declarações de tipo de
  retorno](https://www.php.net/manual/en/functions.returning-values.php#functions.returning-values.type-declaration)
- [Visibilidade de constantes de
  classe](https://www.php.net/manual/en/language.oop5.constants.php)
- [Argumentos
  nomeados](https://www.php.net/manual/en/functions.arguments.php#functions.named-arguments)
- [Classes
  anônimas](https://www.php.net/manual/en/language.oop5.anonymous.php)
- [::class](https://www.php.net/manual/en/language.oop5.basic.php#language.oop5.basic.class.class)
- [Generators](https://www.php.net/manual/en/language.generators.php)
- [Funções
  variádicas](https://www.php.net/manual/en/functions.arguments.php#functions.variable-arg-list)
- [Propriedades
  readonly](https://www.php.net/manual/en/language.oop5.properties.php#language.oop5.properties.readonly-properties)
- [Classes
  readonly](https://www.php.net/manual/en/language.oop5.basic.php#language.oop5.basic.class.readonly)
- [Promoção de propriedades no
  construtor](https://www.php.net/manual/en/language.oop5.decon.php#language.oop5.decon.constructor.promotion)
- [Atributos](https://www.php.net/manual/en/language.attributes.php)

Run static analysis and tests on Yii2 before reusing code in Yii3. Code with
explicit types, small services, and few implicit `Yii::$app` dependencies is
easier to understand and easier to place in the new application.

## Estrutura do projeto

Yii2 applications commonly keep framework roles in top-level directories:

```text
assets/
commands/
config/
controllers/
models/
runtime/
views/
web/
widgets/
```

The Yii2 advanced template splits the same roles by application:

```text
backend/
common/
console/
frontend/
```

The current Yii3 application template groups files into source code,
configuration, public files, and runtime files.

```text
assets/
config/
public/
runtime/
src/
tests/
```

Mapeamentos típicos a considerar:

| Yii2 basic | Yii2 advanced | Yii3 |
|---------------|------------------|------|
| `controllers/` | `frontend/controllers/`, `backend/controllers/` | `src/Web/*/Action.php` or controller-like classes |
| `models/` | `common/models/`, app-specific models | `src/Domain`, `src/Shared`, `src/Web/*`, or `src/Db` by responsibility |
| `views/` | `frontend/views/`, `backend/views/` | templates near the feature, for example `src/Web/HomePage/template.php` |
| `views/layouts/` | app layout directories | layout classes/templates, for example `src/Web/Shared/Layout/Main` |
| `assets/` | app asset bundles | `assets/` for source files and `src/Web/.../*Asset.php` for bundles |
| `web/` | `frontend/web/`, `backend/web/` | `public/` |
| `commands/` | `console/controllers/` | `src/Console/*Command.php` |
| `config/*.php` | app and common config files | `config/common`, `config/web`, `config/console`, `config/environments` |

Não existe um layout obrigatório único. A mudança importante é que
aplicações Yii3 devem agrupar o código por responsabilidade e tornar as
dependências explícitas. Se você vem do template advanced, trate `frontend`
e `backend` como contextos web separados. O código de domínio compartilhado
pode ficar em `src/Shared` ou em pacotes específicos da aplicação.

## Composer e autoloading

Yii2 applications usually require `vendor/autoload.php` and
`vendor/yiisoft/yii2/Yii.php` in `web/index.php`.  Yii3 applications require
only Composer's autoloader and application bootstrap code.

Configure o namespace da sua aplicação com PSR-4:

```json
{
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```

Depois, reconstrua os arquivos de autoload do Composer:

```shell
composer dump-autoload
```

Install Yii3 packages intentionally. Yii3 consists of focused packages, so
features such as database access, forms, validation, assets, data widgets,
authentication, and caching are separate Composer dependencies.

## Configuração e serviços

In Yii2, you configure many services as application components and access
them through the service locator.

```php
$cache = Yii::$app->cache;
$db = Yii::$app->db;
$url = Yii::$app->urlManager->createUrl(['post/view', 'id' => $id]);
```

In Yii3, you configure services for the container and inject them where you
need them.

```php
use Psr\SimpleCache\CacheInterface;
use Yiisoft\Db\Connection\ConnectionInterface;
use Yiisoft\Router\UrlGeneratorInterface;

final readonly class PostService
{
    public function __construct(
        private ConnectionInterface $db,
        private CacheInterface $cache,
        private UrlGeneratorInterface $urlGenerator,
    ) {
    }
}
```

Mova a configuração por grupos:

- aliases para `config/common/aliases.php`;
- definições de rotas para `config/common/routes.php`;
- definições de serviços compartilhadas para `config/common/di/*.php`;
- definições de serviços apenas para web para `config/web/di/*.php`;
- parâmetros e comandos de console para `config/console/*.php`;
- parâmetros compartilhados para `config/common/params.php`;
- sobrescritas por ambiente para `config/environments`.

O grupo `di-console` do template padrão reutiliza as definições
compartilhadas de `config/common/di/*.php`. Se você precisar de definições
de container apenas para o console, adicione os arquivos correspondentes ao
grupo `di-console` em `config/configuration.php` e reconstrua o merge plan.

Veja [Configuração](../concept/configuration.md),
[Aliases](../concept/aliases.md) e [Container de injeção de
dependência](../concept/di-container.md).

## Script de entrada e bootstrap

A Yii2 basic entry script commonly creates the application directly:

```php
defined('YII_DEBUG') or define('YII_DEBUG', true);
defined('YII_ENV') or define('YII_ENV', 'dev');

require __DIR__ . '/../vendor/autoload.php';
require __DIR__ . '/../vendor/yiisoft/yii2/Yii.php';

$config = require __DIR__ . '/../config/web.php';

(new yii\web\Application($config))->run();
```

In Yii3, use the application template entry script as the source of
truth. It loads Composer and bootstraps the configured application
runner. Avoid recreating the old `yii\web\Application` pattern in
`public/index.php`. Put configuration in config files and dependencies in
the container.

Veja [Scripts de entrada](../structure/entry-script.md) e [Fluxo da
aplicação](../start/workflow.md).

## Controllers, actions e roteamento

Yii2 routes usually point to controller action methods:

```php
namespace app\controllers;

use yii\web\Controller;

final class SiteController extends Controller
{
    public function actionIndex(): string
    {
        return $this->render('index');
    }
}
```

O Yii3 não exige classes base de controller. O template de aplicação atual
usa classes de action invocáveis:

```php
namespace App\Web\HomePage;

use Psr\Http\Message\ResponseInterface;
use Yiisoft\Yii\View\Renderer\WebViewRenderer;

final readonly class Action
{
    public function __construct(
        private WebViewRenderer $viewRenderer,
    ) {
    }

    public function __invoke(): ResponseInterface
    {
        return $this->viewRenderer->render(__DIR__ . '/template');
    }
}
```

As rotas são explícitas:

```php
use App\Web;
use Yiisoft\Router\Group;
use Yiisoft\Router\Route;

return [
    Group::create()
        ->routes(
            Route::get('/')
                ->action(Web\HomePage\Action::class)
                ->name('home'),
        ),
];
```

When redesigning a controller flow, list all Yii2 actions and create named
routes for the flows you still need.  Then implement each flow as an
invokable class or a controller-like service. Constructor injection replaces
calls to `Yii::$app` and controller properties.

Veja [Actions](../structure/action.md),
[Middleware](../structure/middleware.md) e [Roteamento e geração de
URLs](../runtime/routing.md).

## Requisições, respostas, sessões e cookies

Yii2 actions often read request data and write response data through
application components:

```php
$id = Yii::$app->request->get('id');
Yii::$app->session->setFlash('success', 'Saved.');

return $this->redirect(['post/view', 'id' => $id]);
```

O Yii3 usa objetos de requisição e resposta PSR-7 e serviços injetáveis:

```php
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ResponseFactoryInterface;
use Psr\Http\Message\ServerRequestInterface;
use Yiisoft\Http\Status;
use Yiisoft\Router\UrlGeneratorInterface;

final readonly class SavePostAction
{
    public function __construct(
        private ResponseFactoryInterface $responseFactory,
        private UrlGeneratorInterface $urlGenerator,
    ) {
    }

    public function __invoke(ServerRequestInterface $request): ResponseInterface
    {
        $id = (int) ($request->getQueryParams()['id'] ?? 0);
        $url = $this->urlGenerator->generate('post/view', ['id' => $id]);

        return $this->responseFactory
            ->createResponse(Status::SEE_OTHER)
            ->withHeader('Location', $url);
    }
}
```

Pense no tratamento de requisições logo no início, porque ele afeta
formulários, filtros, endpoints REST, redirecionamentos e testes.

Veja [Requisição](../runtime/request.md),
[Resposta](../runtime/response.md), [Sessões](../runtime/sessions.md) e
[Cookies](../runtime/cookies.md).

## Views, layouts, assets e URLs

In Yii2, controller rendering finds files under `views/{controller}` and
layouts under `views/layouts`:

```php
return $this->render('view', [
    'model' => $model,
]);
```

No Yii3, o caminho do template é explícito na action:

```php
return $this->viewRenderer->render(__DIR__ . '/view', [
    'post' => $post,
]);
```

Um template do Yii3 recebe uma instância de `Yiisoft\View\WebView` como
`$this`:

```php
use App\Shared\ApplicationParams;
use Yiisoft\Html\Html;
use Yiisoft\View\WebView;

/**
 * @var WebView $this
 * @var ApplicationParams $applicationParams
 * @var string $title
 */

$this->setTitle($title . ' - ' . $applicationParams->name);
?>

<h1><?= Html::encode($title) ?></h1>
```

Os asset bundles passam de `yii\web\AssetBundle` para
`Yiisoft\Assets\AssetBundle`:

```php
namespace App\Web\Shared\Layout\Main;

use Yiisoft\Assets\AssetBundle;

final class MainAsset extends AssetBundle
{
    public ?string $basePath = '@assets/main';
    public ?string $baseUrl = '@assetsUrl/main';
    public ?string $sourcePath = '@assetsSource/main';

    public array $css = [
        'site.css',
    ];
}
```

Registre os assets em um layout ou view pelo gerenciador de assets:

```php
$assetManager->register(MainAsset::class);

$this->addCssFiles($assetManager->getCssFiles());
$this->addJsFiles($assetManager->getJsFiles());
```

Substitua o uso de `yii\helpers\Url` e `Yii::$app->urlManager` por rotas nomeadas e
`Yiisoft\Router\UrlGeneratorInterface`:

```php
$url = $urlGenerator->generate('post/view', ['id' => $post->getId()]);
```

Veja [View](../views/view.md), [Assets](../views/asset.md), [Scripts,
estilos e metatags](../views/script-style-meta.md) e [Template
engines](../views/template-engines.md).

## Formulários e validação

Yii2 frequently combines form data, labels, validation, and sometimes
persistence in a `yii\base\Model` or `yii\db\ActiveRecord` class:

```php
final class ContactForm extends \yii\base\Model
{
    public $name;
    public $email;

    public function rules(): array
    {
        return [
            [['name', 'email'], 'required'],
            ['email', 'email'],
        ];
    }
}
```

O Yii3 separa essas responsabilidades. Use `yiisoft/form-model` para os
dados e metadados do formulário, e `yiisoft/validator` para as regras:

```php
use Yiisoft\FormModel\FormModel;
use Yiisoft\Validator\Rule\Email;
use Yiisoft\Validator\Rule\Required;

final class ContactForm extends FormModel
{
    #[Required]
    public ?string $name = null;

    #[Required]
    #[Email]
    public ?string $email = null;
}
```

Para a renderização de formulários, substitua `yii\widgets\ActiveForm` pelos
campos do `yiisoft/form` e pela integração com form models. Para a
hidratação da entrada, prefira os pacotes de form model e hydrator em vez de
atribuir em massa dados arbitrários da requisição a objetos de persistência.

Veja [Trabalhando com formulários](../start/forms.md), [Validando a
entrada](https://github.com/yiisoft/validator/blob/master/docs/guide/en/README.md),
[yiisoft/form](https://github.com/yiisoft/form) e
[yiisoft/form-model](https://github.com/yiisoft/form-model).

## Active Record e persistência

There are two common Yii3 choices for code that used Yii2 Active Record
classes.

The first path is architectural: move business logic to services and domain
objects, then use repositories for persistence. We recommend this approach
when the Yii2 model combines validation, form scenarios, authorization
checks, mailing, file uploads, and database access in the same class.

The second path is incremental: represent the database model with
[yiisoft/active-record](https://github.com/yiisoft/active-record). This is
closer to Yii2 and can be significantly faster when your Active Record
classes mostly describe tables and relations.

Yii2:

```php
final class Post extends \yii\db\ActiveRecord
{
    public static function tableName(): string
    {
        return '{{%post}}';
    }

    public function rules(): array
    {
        return [
            [['title', 'body'], 'required'],
            ['title', 'string', 'max' => 255],
        ];
    }
}
```

Active Record no Yii3:

```php
use Yiisoft\ActiveRecord\ActiveRecord;

final class Post extends ActiveRecord
{
    protected int $id;
    protected string $title;
    protected string $body;

    public function tableName(): string
    {
        return '{{%post}}';
    }

    public function getId(): ?int
    {
        return $this->id ?? null;
    }

    public function getTitle(): ?string
    {
        return $this->title ?? null;
    }

    public function setTitle(string $title): void
    {
        $this->title = $title;
    }
}
```

Do not move Yii2 `rules()` directly into the Active Record class. In Yii3,
validation belongs to validator rules, form models, command objects, or
services:

```php
use Yiisoft\FormModel\FormModel;
use Yiisoft\Validator\Rule\Length;
use Yiisoft\Validator\Rule\Required;

final class PostInput extends FormModel
{
    #[Required]
    #[Length(max: 255)]
    public ?string $title = null;

    #[Required]
    public ?string $body = null;
}
```

Depois, copie os dados validados para o registro ou passe-os para um serviço
da aplicação:

```php
$post = new Post();
$post->setTitle($input->title);
$post->save();
```

Ao decidir o que reutilizar, verifique cada método do Active Record:

- o mapeamento de tabelas e as relações geralmente podem ir para o
  `yiisoft/active-record`;
- a validação deve ir para o `yiisoft/validator`;
- rótulos e dicas de formulário devem ir para o `yiisoft/form-model`;
- os search models devem virar serviços de consulta/data reader;
- os fluxos de negócio devem virar serviços;
- os eventos devem usar eventos PSR-14 ou eventos específicos de pacotes;
- o uso direto de `Yii::$app->db` deve virar dependências de banco de dados
  injetadas.

Yii2 migrations and Yii3 `yiisoft/db-migration` migrations are not
compatible. Start a new migration history or create structure dumps for the
current schema, then use Yii3 migrations for future schema changes.

Veja [Trabalhando com bancos de dados](../start/databases.md),
[Migrations](../databases/db-migrations.md) e
[yiisoft/active-record](https://github.com/yiisoft/active-record).

## GridView e widgets de dados

Yii2 `GridView` is commonly used with `ActiveDataProvider`:

```php
use yii\grid\GridView;

echo GridView::widget([
    'dataProvider' => $dataProvider,
    'filterModel' => $searchModel,
    'columns' => [
        'id',
        'title',
        'created_at:datetime',
        ['class' => 'yii\grid\ActionColumn'],
    ],
]);
```

O Yii3 usa o
[yiisoft/yii-dataview](https://github.com/yiisoft/yii-dataview). Ele
renderiza dados a partir de um data reader e usa configuração fluente do
widget:

```php
use Yiisoft\Data\Reader\ReadableDataInterface;
use Yiisoft\Yii\DataView\Column\DataColumn;
use Yiisoft\Yii\DataView\GridView\Column\ActionColumn;
use Yiisoft\Yii\DataView\GridView\GridView;

/**
 * @var ReadableDataInterface $dataReader
 */

echo GridView::widget()
    ->dataReader($dataReader)
    ->columns(
        new DataColumn('id'),
        new DataColumn('title', header: 'Title'),
        new DataColumn('created_at', header: 'Created'),
        new ActionColumn(),
    );
```

Para ordenação, paginação, filtragem e URLs de actions, conecte o widget ao
Yii Router:

```php
use Yiisoft\Yii\DataView\YiiRouter\ActionColumnUrlConfig;
use Yiisoft\Yii\DataView\YiiRouter\ActionColumnUrlCreator;
use Yiisoft\Yii\DataView\YiiRouter\UrlCreator;
use Yiisoft\Yii\DataView\YiiRouter\UrlParameterProvider;

echo GridView::widget()
    ->dataReader($dataReader)
    ->urlParameterProvider(new UrlParameterProvider($currentRoute))
    ->urlCreator(new UrlCreator($urlGenerator))
    ->columns(
        new DataColumn('id'),
        new DataColumn('title'),
        new ActionColumn(
            urlCreator: new ActionColumnUrlCreator($urlGenerator, $currentRoute),
            urlConfig: new ActionColumnUrlConfig(baseRouteName: 'post'),
        ),
    );
```

A Yii2 search model usually becomes a query service that:

1. lê os parâmetros de filtro e ordenação da requisição;
2. valida esses parâmetros com `yiisoft/validator`;
3. monta uma consulta ao banco de dados ou ao repositório;
4. expõe um data reader para o GridView.

Veja [Usando htmx para recarregamentos
parciais](../../cookbook/using-htmx-for-partial-reloads.md) para um fluxo
completo de GridView no Yii3 e a [documentação do GridView do
yii-dataview](https://github.com/yiisoft/yii-dataview/blob/master/docs/en/guide/gridview.md).

## Filtros, middleware e controle de acesso

Yii2 controller filters and behaviors usually look like this:

```php
public function behaviors(): array
{
    return [
        'access' => [
            'class' => \yii\filters\AccessControl::class,
            'rules' => [
                ['allow' => true, 'roles' => ['@']],
            ],
        ],
    ];
}
```

No Yii3, o processamento das requisições é baseado em middleware. Mova
responsabilidades transversais, como autenticação, autorização, parsing do
corpo, negociação de idioma, verificação de CSRF e tratamento de erros, para
middlewares ou serviços dedicados. Mantenha as actions focadas no fluxo de
requisição que elas implementam.

Veja [Middleware](../structure/middleware.md),
[Autenticação](../security/authentication.md) e
[Autorização](../security/authorization.md).

## Comandos de console

Yii2 console commands extend `yii\console\Controller`:

```php
final class ReportController extends \yii\console\Controller
{
    public function actionSend(): int
    {
        // ...
        return self::EXIT_CODE_NORMAL;
    }
}
```

Os comandos de console do Yii3 são serviços em `src/Console`:

```php
namespace App\Console;

use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;

#[AsCommand(name: 'report/send')]
final class SendReportCommand extends Command
{
    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        // ...
        return Command::SUCCESS;
    }
}
```

Passe as dependências dos comandos para injeção pelo construtor e registre
os comandos na configuração de console.

Veja [Aplicações de console](../tutorial/console-applications.md).

## APIs REST

Yii2 REST controllers, serializers, and response formatters do not move
directly to Yii3. Start from PSR-7 responses and explicit routing. Build one
resource at a time:

1. defina rotas para as operações de coleção e de item;
2. injete as dependências de requisição, persistência, serializer e response
   factory;
3. valide a entrada com `yiisoft/validator`;
4. retorne respostas JSON pelos helpers de resposta do Yii3 ou por factories
   PSR-7;
5. mova a autenticação e o rate limiting para middlewares.

Veja [Resposta](../runtime/response.md),
[Autenticação](../security/authentication.md) e
[Autorização](../security/authorization.md).

## Testes

Do not wait until you finish the entire Yii3 application to write tests. For
each new request flow, add:

- testes unitários para serviços e validadores;
- testes funcionais para actions e middlewares;
- testes end-to-end para os fluxos críticos no navegador;
- análise estática para verificações de tipo mais rigorosas.

O código Yii3 é mais explícito, então os testes devem verificar os serviços
diretamente, em vez de montar grandes arrays de componentes da aplicação.

Veja [Visão geral dos testes](../testing/overview.md), [Testes
unitários](../testing/unit.md), [Testes
funcionais](../testing/functional.md) e [Testes
end-to-end](../testing/end-to-end.md).

## Refactoring Yii2 code before reusing it

These changes are useful even if the old application stays on Yii2 for a
while:

- Substitua o acesso a `Yii::$app` no código de domínio por argumentos do
  construtor.
- Tire as consultas dos controllers e views e leve-as para repositórios ou
  serviços de consulta.
- Tire os fluxos de negócio das classes Active Record.
- Separe os form models dos models de persistência.
- Adicione tipos de retorno e tipos de parâmetros.
- Substitua arrays de rotas espalhados pelas views por constantes de rotas
  nomeadas ou métodos helper.
- Adicione testes em torno de cada fluxo antes de reconstruí-lo no Yii3.

The less framework state your Yii2 code assumes, the easier it is to decide
what to reuse and what to redesign for Yii3.
