# Actualizar desde la versión 2.0

> If you haven't used Yii2, you can skip this section and get directly to "[getting started](../start/prerequisites.md)"
> section.

Yii3 keeps many Yii ideas, but it is not a drop-in replacement for Yii2. It
uses PHP 8 features, PSR interfaces, dependency injection, explicit package
composition, and a different application template. Use your Yii2 experience
to design a new Yii3 application deliberately instead of trying to reproduce
the old application structure.

Para la aplicación de origen, toma como referencia:

- [yiisoft/yii2-app-basic](https://github.com/yiisoft/yii2-app-basic)
- [yiisoft/yii2-app-advanced](https://github.com/yiisoft/yii2-app-advanced)

Para la estructura de destino, toma como referencia:

- [yiisoft/app](https://github.com/yiisoft/app)
- [Guía de Yii3](../index.md)

Before starting, [check maintenance policy and end-of-life dates for
Yii2](https://www.yiiframework.com/release-cycle).  Maintaining a mature
Yii2 application can be a valid choice. A Yii3 project is most useful when
you want the new package ecosystem, stricter typing, PSR middleware, and a
more explicit architecture.

## Enfoque recomendado

Use the old application to guide the design of your new Yii3
application. The old project tells you which routes, forms, database tables,
business rules, and user workflows matter. The Yii3 project should decide
again where these responsibilities belong.

Constrúyela por porciones verticales:

1. Crea una nueva aplicación Yii3 con `yiisoft/app`.
2. Configura la autocarga de Composer y añade solo el código necesario para
   la porción que estás construyendo.
3. Define la configuración y las rutas antes de escribir las acciones.
4. Construye un flujo de solicitud cada vez: ruta, acción, modelo de
   entrada, servicio, persistencia, vista, assets y pruebas.
5. Keep the Yii2 application running until you verify each flow in Yii3.

Avoid moving the whole directory tree first. Yii3's defaults are
intentionally different, and a mechanical copy tends to preserve Yii2
service-locator assumptions. Prefer small, reviewed decisions over carrying
old structure forward because it is familiar.

## Prepare the Yii2 application

Useful preparation can happen before the Yii3 application is ready. These
refactorings improve the Yii2 project itself and make the later rewrite less
dependent on hidden framework state:

- Sustituye el acceso a `Yii::$app` en el código reutilizable por argumentos
  del constructor cuando sea viable. Si una refactorización completa hacia
  la inyección de dependencias es demasiado grande, mantén las llamadas a
  `Yii::$app` cerca de los controladores y widgets, y pasa explícitamente
  los valores y servicios al código de nivel inferior.
- Introduce repositorios o servicios de consulta para las lecturas de la
  base de datos que ahora están repartidas entre controladores, vistas,
  widgets y métodos de Active Record. Yii3 no exige Active Record para la
  persistencia, así que la frontera de un repositorio te da un lugar natural
  para cambiar la implementación más adelante.
- Separa las reglas de negocio de la infraestructura del framework. El
  código de dominio que no extiende clases de Yii, no lee el estado global
  de la aplicación ni renderiza vistas es mucho más fácil de reutilizar o
  reescribir.
- Move reusable behavior into Yii2 components or services instead of keeping
  it inside large controllers and Active Record classes. You configure and
  inject services differently in Yii3, but the responsibility boundary is
  similar.
- Añade pruebas para las rutas y los flujos de trabajo que planeas
  reconstruir primero. Se convertirán en la especificación ejecutable de la
  porción de Yii3.

Por ejemplo, en lugar de leer los datos del histórico de publicaciones
directamente desde varios controladores o widgets, crea un pequeño servicio
que describa la necesidad de la aplicación:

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

La implementación de Yii3 puede seguir usando Active Record, o puede usar
consultas de `yiisoft/db`. Lo importante es que los controladores y las
vistas ya no necesiten conocer ese detalle.

## Qué aprender antes de empezar

Merece la pena conocer algunas decisiones de la plantilla de aplicación de
Yii3 antes de empezar a trasladar funcionalidades:

- [Docker](https://www.docker.com/get-started/). La plantilla de aplicación
  predeterminada de Yii3 incluye configuración de Docker. Usarla proporciona
  a cada aplicación su propio entorno reproducible y reduce las diferencias
  entre el desarrollo local y producción.
- [Variables de
  entorno](https://en.wikipedia.org/wiki/Environment_variable). Las
  plantillas de Yii3 suelen usarlas para los ajustes específicos de cada
  entorno y para los secretos, sobre todo en despliegues basados en
  Docker. Sigue la misma idea que la [configuración de las aplicaciones de
  12 factores](https://12factor.net/config).
- [Acciones](../structure/action.md). Yii3 no exige heredar de un
  controlador. Una ruta puede apuntar a cualquier callable, y la plantilla
  predeterminada usa clases de acción invocables.
- [Application structure](../structure/overview.md). Yii3's default
  structure is different from Yii2. The structure is flexible, but start
  with the Yii3 template and change it only when the application needs it.

## Requisitos de PHP

Yii3 application templates require PHP 8.2 or above. As a result,
application code can use language features that were not common in Yii2
applications:

- [Declaraciones de
  tipo](https://www.php.net/manual/en/functions.arguments.php#functions.arguments.type-declaration)
- [Declaraciones de tipo de
  retorno](https://www.php.net/manual/en/functions.returning-values.php#functions.returning-values.type-declaration)
- [Visibilidad de las constantes de
  clase](https://www.php.net/manual/en/language.oop5.constants.php)
- [Argumentos con
  nombre](https://www.php.net/manual/en/functions.arguments.php#functions.named-arguments)
- [Clases
  anónimas](https://www.php.net/manual/en/language.oop5.anonymous.php)
- [::class](https://www.php.net/manual/en/language.oop5.basic.php#language.oop5.basic.class.class)
- [Generadores](https://www.php.net/manual/en/language.generators.php)
- [Funciones
  variádicas](https://www.php.net/manual/en/functions.arguments.php#functions.variable-arg-list)
- [Propiedades de solo
  lectura](https://www.php.net/manual/en/language.oop5.properties.php#language.oop5.properties.readonly-properties)
- [Clases de solo
  lectura](https://www.php.net/manual/en/language.oop5.basic.php#language.oop5.basic.class.readonly)
- [Promoción de propiedades en el
  constructor](https://www.php.net/manual/en/language.oop5.decon.php#language.oop5.decon.constructor.promotion)
- [Atributos](https://www.php.net/manual/en/language.attributes.php)

Run static analysis and tests on Yii2 before reusing code in Yii3. Code with
explicit types, small services, and few implicit `Yii::$app` dependencies is
easier to understand and easier to place in the new application.

## Estructura del proyecto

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

Las correspondencias habituales que conviene tener en cuenta son:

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

No hay una única estructura obligatoria. El cambio importante es que las
aplicaciones Yii3 deben agrupar el código por responsabilidad y hacer
explícitas las dependencias. Si vienes de la plantilla avanzada, trata
`frontend` y `backend` como contextos web independientes. El código de
dominio compartido puede estar en `src/Shared` o en paquetes específicos de
la aplicación.

## Composer y autocarga

Yii2 applications usually require `vendor/autoload.php` and
`vendor/yiisoft/yii2/Yii.php` in `web/index.php`.  Yii3 applications require
only Composer's autoloader and application bootstrap code.

Configura el espacio de nombres de tu aplicación con PSR-4:

```json
{
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```

Después, vuelve a generar los archivos de autocarga de Composer:

```shell
composer dump-autoload
```

Install Yii3 packages intentionally. Yii3 consists of focused packages, so
features such as database access, forms, validation, assets, data widgets,
authentication, and caching are separate Composer dependencies.

## Configuración y servicios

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

Traslada la configuración por grupos:

- los alias, a `config/common/aliases.php`;
- las definiciones de rutas, a `config/common/routes.php`;
- las definiciones de servicios compartidas, a `config/common/di/*.php`;
- las definiciones de servicios exclusivas de la web, a
  `config/web/di/*.php`;
- los parámetros y comandos de consola, a `config/console/*.php`;
- los parámetros compartidos, a `config/common/params.php`;
- las sobrescrituras por entorno, a `config/environments`.

El grupo `di-console` de la plantilla predeterminada reutiliza las
definiciones compartidas de `config/common/di/*.php`. Si necesitas
definiciones del contenedor exclusivas de la consola, añade los archivos
correspondientes al grupo `di-console` en `config/configuration.php` y
vuelve a generar el plan de fusión.

Consulta [Configuración](../concept/configuration.md),
[Alias](../concept/aliases.md) e [Inyección de dependencias y
contenedor](../concept/di-container.md).

## Script de entrada y arranque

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

Consulta [Scripts de entrada](../structure/entry-script.md) y [Flujo de
trabajo de la aplicación](../start/workflow.md).

## Controladores, acciones y enrutamiento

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

Yii3 no requiere clases base de controlador. La plantilla de aplicación
actual usa clases de acción invocables:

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

Las rutas son explícitas:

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

Consulta [Acciones](../structure/action.md),
[Middleware](../structure/middleware.md) y [Enrutamiento y generación de
URL](../runtime/routing.md).

## Solicitudes, respuestas, sesiones y cookies

Yii2 actions often read request data and write response data through
application components:

```php
$id = Yii::$app->request->get('id');
Yii::$app->session->setFlash('success', 'Saved.');

return $this->redirect(['post/view', 'id' => $id]);
```

Yii3 usa objetos de solicitud y respuesta PSR-7 y servicios inyectables:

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

Diseña pronto el manejo de las solicitudes, porque afecta a los formularios,
los filtros, los endpoints REST, las redirecciones y las pruebas.

Consulta [Solicitud](../runtime/request.md),
[Respuesta](../runtime/response.md), [Sesiones](../runtime/sessions.md) y
[Cookies](../runtime/cookies.md).

## Vistas, layouts, assets y URL

In Yii2, controller rendering finds files under `views/{controller}` and
layouts under `views/layouts`:

```php
return $this->render('view', [
    'model' => $model,
]);
```

En Yii3, la ruta de la plantilla es explícita en la acción:

```php
return $this->viewRenderer->render(__DIR__ . '/view', [
    'post' => $post,
]);
```

Una plantilla de Yii3 recibe una instancia de `Yiisoft\View\WebView` como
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

Los paquetes de assets pasan de `yii\web\AssetBundle` a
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

Registra los assets en un layout o una vista mediante el gestor de assets:

```php
$assetManager->register(MainAsset::class);

$this->addCssFiles($assetManager->getCssFiles());
$this->addJsFiles($assetManager->getJsFiles());
```

Sustituye el uso de `yii\helpers\Url` y `Yii::$app->urlManager` por rutas con nombre y
`Yiisoft\Router\UrlGeneratorInterface`:

```php
$url = $urlGenerator->generate('post/view', ['id' => $post->getId()]);
```

Consulta [Vistas](../views/view.md), [Assets](../views/asset.md), [Scripts,
estilos y metaetiquetas](../views/script-style-meta.md) y [Motores de
plantillas](../views/template-engines.md).

## Formularios y validación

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

Yii3 separa estas responsabilidades. Usa `yiisoft/form-model` para los datos
y metadatos del formulario, y `yiisoft/validator` para las reglas:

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

Para renderizar formularios, sustituye `yii\widgets\ActiveForm` por los
campos de `yiisoft/form` y su integración con los modelos de
formulario. Para hidratar la entrada, es preferible usar los paquetes
form-model e hydrator en lugar de asignar de forma masiva datos arbitrarios
de la solicitud a objetos de persistencia.

Consulta [Trabajar con formularios](../start/forms.md), [Validar la
entrada](https://github.com/yiisoft/validator/blob/master/docs/guide/en/README.md),
[yiisoft/form](https://github.com/yiisoft/form) y
[yiisoft/form-model](https://github.com/yiisoft/form-model).

## Active Record y persistencia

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

Active Record de Yii3:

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

Después, copia los datos validados en el registro o pásalos a un servicio de
la aplicación:

```php
$post = new Post();
$post->setTitle($input->title);
$post->save();
```

Para decidir qué reutilizar, revisa cada método de Active Record:

- el mapeo de tablas y las relaciones normalmente pueden pasar a
  `yiisoft/active-record`;
- la validación debe pasar a `yiisoft/validator`;
- las etiquetas y los textos de ayuda de los formularios deben pasar a
  `yiisoft/form-model`;
- los modelos de búsqueda deben convertirse en servicios de consulta o de
  lectura de datos;
- los flujos de negocio deben convertirse en servicios;
- los eventos deben usar eventos PSR-14 o eventos específicos del paquete;
- el uso directo de `Yii::$app->db` debe convertirse en dependencias de base
  de datos inyectadas.

Yii2 migrations and Yii3 `yiisoft/db-migration` migrations are not
compatible. Start a new migration history or create structure dumps for the
current schema, then use Yii3 migrations for future schema changes.

Consulta [Trabajar con bases de datos](../start/databases.md),
[Migraciones](../databases/db-migrations.md) y
[yiisoft/active-record](https://github.com/yiisoft/active-record).

## GridView y widgets de datos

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

Yii3 usa
[yiisoft/yii-dataview](https://github.com/yiisoft/yii-dataview). Renderiza
datos a partir de un lector de datos (data reader) y usa una configuración
fluida del widget:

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

Para la ordenación, la paginación, el filtrado y las URL de las acciones,
conecta el widget con Yii Router:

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

1. lee los parámetros de filtrado y ordenación de la solicitud;
2. los valida con `yiisoft/validator`;
3. construye una consulta a la base de datos o al repositorio;
4. expone un lector de datos al GridView.

Consulta [Usar htmx para recargas
parciales](../../cookbook/using-htmx-for-partial-reloads.md) para ver un
flujo completo de GridView en Yii3, y la [documentación de GridView de
yii-dataview](https://github.com/yiisoft/yii-dataview/blob/master/docs/en/guide/gridview.md).

## Filtros, middleware y control de acceso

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

En Yii3, el procesamiento de las solicitudes se basa en middleware. Traslada
las responsabilidades transversales, como la autenticación, la autorización,
el análisis del cuerpo de la solicitud, la negociación del idioma (locale),
las comprobaciones CSRF y el manejo de errores, a middlewares o servicios
dedicados. Mantén las acciones centradas en el flujo de solicitud que
implementan.

Consulta [Middleware](../structure/middleware.md),
[Autenticación](../security/authentication.md) y
[Autorización](../security/authorization.md).

## Comandos de consola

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

Los comandos de consola de Yii3 son servicios en `src/Console`:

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

Traslada las dependencias de los comandos a la inyección por constructor y
registra los comandos en la configuración de consola.

Consulta [Aplicaciones de consola](../tutorial/console-applications.md).

## API REST

Yii2 REST controllers, serializers, and response formatters do not move
directly to Yii3. Start from PSR-7 responses and explicit routing. Build one
resource at a time:

1. define las rutas para las operaciones sobre colecciones y sobre
   elementos;
2. inyecta las dependencias de solicitud, persistencia, serialización y
   factoría de respuestas;
3. valida la entrada con `yiisoft/validator`;
4. devuelve respuestas JSON mediante los helpers de respuesta de Yii3 o
   factorías PSR-7;
5. traslada la autenticación y la limitación de la tasa de solicitudes a
   middleware.

Consulta [Respuesta](../runtime/response.md),
[Autenticación](../security/authentication.md) y
[Autorización](../security/authorization.md).

## Pruebas

Do not wait until you finish the entire Yii3 application to write tests. For
each new request flow, add:

- pruebas unitarias para los servicios y los validadores;
- pruebas funcionales para las acciones y los middlewares;
- pruebas de extremo a extremo para los flujos críticos en el navegador;
- análisis estático para comprobaciones de tipos más estrictas.

El código de Yii3 es más explícito, así que las pruebas deben verificar
directamente los servicios en lugar de construir grandes arrays de
componentes de la aplicación.

Consulta [Pruebas](../testing/overview.md), [Pruebas
unitarias](../testing/unit.md), [Pruebas
funcionales](../testing/functional.md) y [Pruebas de extremo a
extremo](../testing/end-to-end.md).

## Refactoring Yii2 code before reusing it

These changes are useful even if the old application stays on Yii2 for a
while:

- Sustituye el acceso a `Yii::$app` en el código de dominio por argumentos
  del constructor.
- Saca las consultas de los controladores y las vistas y llévalas a
  repositorios o servicios de consulta.
- Saca los flujos de negocio de las clases Active Record.
- Separa los modelos de formulario de los modelos de persistencia.
- Añade tipos de retorno y tipos de parámetros.
- Sustituye los arrays de rutas dispersos por las vistas por constantes de
  rutas con nombre o métodos auxiliares.
- Añade pruebas para cada flujo antes de reconstruirlo en Yii3.

The less framework state your Yii2 code assumes, the easier it is to decide
what to reuse and what to redesign for Yii3.
