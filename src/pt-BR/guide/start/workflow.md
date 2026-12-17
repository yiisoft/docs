# Fluxo da aplicação

After installing Yii, you have a working Yii application.  This section
introduces the application's built-in functionality, code structure, and
request handling.

Diferente do próprio framework, depois que você instala um template de
projeto, ele é todo seu.  Você pode adicionar ou remover código e mudar o
que precisar.

## Funcionalidades

A aplicação instalada tem apenas uma página, acessível em
`http://localhost/`.  Ela usa um layout comum que você pode reaproveitar nas
próximas páginas.

<!--
You should also see a toolbar at the bottom of the browser window.
This is useful [debugger tool](https://github.com/yiisoft/yii-debug) provided by Yii to record and display a lot of
debugging information, such as log messages, response statuses, the database queries run, and so on.
-->

The project also includes a console script. Run it with `./yii` or, in case
of Docker, `make yii`.  Use this script to run background and maintenance
tasks for the application, which the [Console Application
Section](../tutorial/console-applications.md) describes.

## Debugger experimental

O Yii tem um debugger que coleta dados de debug das requisições web e os
expõe pelo [Yii Dev Panel](https://yiisoft.github.io/yii-dev-panel/). O
debugger ainda está em desenvolvimento. Ele não foi lançado como pacote
estável, e a API, as rotas e a configuração podem mudar ou ser
descontinuadas.

Para testar a versão de desenvolvimento atual, instale o pacote da API de
debug:

```shell
composer require yiisoft/yii-debug-api:^3.0@dev
```

Ative o modo debug no `.env`:

```dotenv
APP_DEBUG=true
```

O pacote registra as rotas automaticamente. Inicie a aplicação e abra
`/debug` para conferir se a API de debug está disponível. Depois abra o [Yii
Dev Panel](https://yiisoft.github.io/yii-dev-panel/) e informe a URL da sua
aplicação.

> [!CAUTION]
> Use o modo debug no desenvolvimento local. Em produção, mantenha `APP_DEBUG=false` e não exponha as rotas de debug publicamente.

## Estrutura da aplicação

Os diretórios e arquivos mais importantes da sua aplicação são (considerando
que o diretório raiz da aplicação é `app`):

```
assets/                 Arquivos-fonte dos asset bundles.
config/                 Arquivos de configuração.
    common/             Configuração comum e definições de DI.
    console/            Configuração específica do console.
    environments/       Configuração por ambiente (dev/test/prod).
    web/                Configuração específica da web.
docker/                 Arquivos específicos do Docker.
public/                 Arquivos acessíveis publicamente pela internet.
    assets/             Assets publicados/compilados.
    index.php           Script de entrada.
runtime/                Arquivos gerados em tempo de execução.
src/                    Código-fonte da aplicação.
    Console/            Comandos de console.
    Shared/             Código compartilhado entre as aplicações web e console.
    Web/                Código específico da web (actions, handlers, layout).
        Shared/         Componentes web compartilhados.
            Layout/     Componentes e templates de layout.
    Environment.php     Classe de configuração do ambiente.
tests/                  Conjunto de testes Codeception da aplicação.
    Console/            Testes dos comandos de console.
    Functional/         Testes funcionais.
    Unit/               Testes unitários.
    Web/                Testes das actions web.
vendor/                 Pacotes do Composer instalados.
Makefile                Configuração do comando make.
yii                     Ponto de entrada da aplicação de console.
```

In general, the files in the application fall into two groups: those under
`app/public` and those under other directories. A browser can access files
in `app/public` directly over HTTP.  Keep files in other directories
private.

Each application has an entry script `public/index.php`, the only
web-accessible PHP script in the application.  The entry script uses an
[application runner](https://github.com/yiisoft/yii-runner) and a PSR-7
package to create an object that represents the incoming request. It passes
this object to an [application](../structure/application.md)  instance. The
application executes a set of middleware sequentially to process the
request.  It then passes the result to the emitter, which sends the response
to the browser.

Dependendo dos middlewares que você usa, a aplicação pode se comportar de
forma diferente. Por padrão, um router usa a URL requisitada e a
configuração para escolher um handler e executá-lo para produzir a resposta.

Você pode saber mais sobre o template de aplicação na [documentação do
pacote yiisoft/app](https://github.com/yiisoft/app/blob/master/README.md).

## Ciclo de vida da requisição

O diagrama a seguir mostra como uma aplicação trata uma requisição.

```mermaid
flowchart LR
  user[User's client] --> index
  index[index.php] --> DI[Initialize Dependency Container]
  config[configs] -.-> DI
  DI --> RequestFactory[RequestFactory]
  RequestFactory -->|Request| app[Application]
  app -->|Request| middleware[Middleware]
  middleware -->|Request| router[Router]
  router -->|Request| action[Action Handler]
  action -->|Response| emitter[SapiEmitter]
  router -->|Response| emitter
  middleware -->|Response| emitter
  app -->|Response| emitter
  emitter --> user
```

1. Um usuário faz uma requisição para o [script de
   entrada](../structure/entry-script.md) `public/index.php`.
2. O script de entrada, com a ajuda do application runner, carrega a
   [configuração](../concept/configuration.md) do container e cria uma
   instância da [aplicação](../structure/application.md) e os serviços
   necessários para tratar a requisição.
3. A request factory cria um objeto de requisição a partir da requisição
   bruta que veio do usuário.
4. A aplicação passa o objeto de requisição pelo array de middlewares
   configurado. Um deles normalmente é o router.
5. O router descobre qual handler executar com base na requisição e na
   configuração.
6. O handler pode carregar alguns dados, possivelmente de um banco de dados.
7. O handler monta uma resposta usando esses dados, diretamente ou com a
   ajuda do pacote de view.
8. O emitter recebe a resposta e cuida de enviá-la para o navegador do
   usuário.
