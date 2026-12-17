# A

## acción (action)

Action is a callable, class, or class method that handles a matched route
and returns a response.  Read more in [Actions](structure/action.md).

## alias

Alias is a string used by Yii to refer to the class or directory such as
`@app/vendor`.  Read more in [Aliases](concept/aliases.md).

## aplicación (application)

Application is an object that starts up, handles a request through
configured middleware, and shuts down.  Read more in
[Application](structure/application.md).

## asset

Asset refers to a resource file. Typically, it contains JavaScript or CSS
code but can be any static content accessed via HTTP.  Read more in
[Assets](views/asset.md).

## asset bundle (paquete de assets)

An asset bundle is a PHP class that declares a group of CSS, JavaScript,
image, or font files that you should publish and register together.  Read
more in [Asset Bundles](views/asset.md#asset-bundles).

## autenticación (authentication)

Authentication is the process of determining the identity of the current
user.  Read more in [Authentication](security/authentication.md).

## autorización (authorization)

Authorization checks whether an authenticated or anonymous user has
permission to perform an action.  Read more in
[Authorization](security/authorization.md).

## autocarga (autoloading)

Autoloading is the process of loading PHP classes automatically when they
are first used.  Read more in [Class autoloading](concept/autoloading.md).

# B

## bootstrap (arranque)

Bootstrap is application startup code that prepares services, configuration,
and runtime state before request handling.  Read more in
[Configuration](concept/configuration.md).

# C

## configuración (configuration)

Configuration may refer either to the process of setting properties of an
object or to a configuration file that stores settings for an object, or a
class of objects.  Read more in [Configuration](concept/configuration.md).

## contenedor (container)

Container is an object that creates services, resolves their dependencies,
and returns configured instances.  Read more in [DI
container](concept/di-container.md#di-container).

## controlador (controller)

Controller is a class that groups action methods for related routes.  Read
more in [Actions](structure/action.md).

## cookie

Cookie is a small piece of data stored by a browser and sent with later
requests to the same site.  Read more in [Cookies](runtime/cookies.md).

## CSRF

CSRF means cross-site request forgery, an attack where another site tries to
make a user's browser submit an unwanted request to your application.  Read
more in [Avoiding CSRF](security/best-practices.md#avoiding-csrf).

# D

## DI

Dependency injection is a programming technique where an object receives its
dependencies from the outside.  Read more in [Dependency injection and
container](concept/di-container.md).

# E

## entry script (script de entrada)

Entry script is the first PHP script executed for a web or console
application.  Read more in [Entry scripts](structure/entry-script.md).

## evento (event)

An event is an object that represents something that happened. You can pass
it to listeners.  Read more in [Events](concept/events.md).

# H

## handler (manejador)

Handler is callable code selected by routing or middleware to process a
request and produce a response.  Read more in [Routing and URL
generation](runtime/routing.md).

# I

## instalación (installation)

La instalación es el proceso de preparar algo para que funcione, ya sea
siguiendo un archivo readme o ejecutando un script preparado para ello. En
el caso de Yii, consiste en establecer los permisos y cumplir los requisitos
de software.

# L

## layout

Layout is a view template that wraps page-specific content with shared page
structure.  Read more in [Working with
layouts](views/view.md#working-with-layouts).

# M

## migración (migration)

Migration is a versioned PHP class that applies or reverts a database schema
or data change.  Read more in [Migrations](databases/db-migrations.md).

## middleware

Middleware is a processor in the request processing stack. Given a request,
it may either produce a response or do some action and pass processing to
the next middleware.  Read more in [Middleware](structure/middleware.md).

## modelo (model)

Model is an object that represents application data and usually contains
validation or business rules for that data.  Read more in [Working with
forms](start/forms.md).

## módulo (module)

The module is a namespace that groups some code based on a use-case. It's
typically used within the main application and can contain any source
code. It can also define additional URL handlers or console commands.

# N

## namespace (espacio de nombres)

Un espacio de nombres es una [funcionalidad del lenguaje
PHP](https://www.php.net/manual/en/language.namespaces.php) que permite
agrupar varias clases bajo un nombre determinado.

# P

## paquete (package)

Un paquete suele referirse a un [paquete de
Composer](https://getcomposer.org/doc/). Es código listo para reutilizarse y
redistribuirse que se puede instalar automáticamente con un gestor de
paquetes.

## parámetro (parameter)

A parameter is a configuration value that application or package config
files can use.  Read more in
[Parameters](concept/configuration.md#parameters).

# Q

## queue (cola)

Una cola es una estructura de datos que procesa los elementos en orden de
llegada (el primero en entrar es el primero en salir). Yii tiene el paquete
[yiisoft/queue](https://github.com/yiisoft/queue).

# R

## request (solicitud)

Request is a PSR-7 object that represents an incoming HTTP message,
including method, URI, headers, body, uploaded files, and attributes.  Read
more in [Request](runtime/request.md).

## response (respuesta)

Response is a PSR-7 object that represents an outgoing HTTP message,
including status code, headers, and body.  Read more in
[Response](runtime/response.md).

## ruta (route)

A route specifies which action or middleware should handle a given request
method and URL pattern.  Read more in [Routing and URL
generation](runtime/routing.md).

## regla (rule)

Una regla suele referirse a una regla de validación del paquete
[yiisoft/validator](https://github.com/yiisoft/validator). Contiene un
conjunto de parámetros para comprobar si un conjunto de datos es válido. El
procesamiento real lo hace el "manejador de la regla" (rule handler).

# S

## servicio (service)

Service is a focused object that performs application work or provides
infrastructure behavior and is usually stored in the DI container.  Read
more in [Service components](../cookbook/organizing-code/service.md).

## service provider (proveedor de servicios)

Service provider is a class that registers related service definitions for
the DI container.  Read more in [Service
providers](concept/configuration.md#service-providers).

## sesión (session)

Session is server-side storage associated with a browser across multiple
requests.  Read more in [Sessions](runtime/sessions.md).

# T

## template (plantilla)

Template is a file used by a view or template engine to produce presentation
output such as HTML.  Read more in [Views](views/view.md).

# V

## vendor

Un vendor es una organización o un desarrollador individual que proporciona
código en forma de paquetes. También puede referirse al [directorio `vendor`
de Composer](https://getcomposer.org/doc/).

## vista (view)

View is responsible for presenting data to end users, usually by executing a
template with provided data.  Read more in [Views](views/view.md).

# W

## widget

Widget is a reusable view component that renders a piece of user interface.
Read more in [Widgets](views/widget.md).
