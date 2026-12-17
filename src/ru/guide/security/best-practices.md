# Лучшие практики безопасности

Below, we'll review common security principles and describe how to avoid
threats when developing applications using Yii.  Most of these principles
apply to web and software development in general. Follow the links for
further reading.


## Основные принципы

Two main security principles apply to every application.

1. Фильтрация ввода.
2. Экранирование вывода.


### Фильтрация ввода

Filter input means that you should never consider input safe, and you should
always check if the value you've got is actually among allowed ones.  For
example, suppose users can sort by `title`, `created_at`, or `status`.
Check that the field name matches one of these three options as soon as you
receive it.  In terms of basic PHP, that would look like the following:

```php
$sortBy = $_GET['sort'];
if (!in_array($sortBy, ['title', 'created_at', 'status'])) {
	throw new \InvalidArgumentException('Invalid sort value.');
}
```

In Yii, most probably you'll use form validation to do similar checks.

Дополнительная информация по теме:

- <https://owasp.org/www-community/vulnerabilities/Improper_Data_Validation>
- <https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html>


### Экранирование вывода

Экранирование вывода означает, что в зависимости от контекста, в котором вы используете данные, вам следует добавить 
к ним специальные символы, чтобы экранировать их значение.
В контексте HTML вы должны экранировать `<`, `>` и похожие специальные символы.
В контексте JavaScript или SQL это будет другой набор символов.
Так как ручное экранирование чревато ошибками, Yii предоставляет различные утилиты для экранирования в различных контекстах.

Дополнительная информация по теме:

- <https://owasp.org/www-community/attacks/Command_Injection>
- <https://owasp.org/www-community/attacks/Code_Injection>
- <https://owasp.org/www-community/attacks/xss/>


## Как избежать SQL-инъекций

SQL-инъекции происходят, когда текст запроса формируется склеиванием
неэкранированных строк, как показано ниже:

```php
$username = $_GET['username'];
$sql = "SELECT * FROM user WHERE username = '$username'";
```

Вместо того чтобы подставлять корректное имя пользователя, злоумышленник
может передать в ваше приложение что-то вроде
`'; DROP TABLE user; --`. В результате SQL будет следующий:

```sql
SELECT * FROM user WHERE username = ''; DROP TABLE user; --'
```

This valid query searches for users with an empty username and then drops
the `user` table.  That will likely break the website and cause data
loss. Make sure you have regular backups.

Make sure to either use PDO prepared statements directly or ensure that the
library you prefer is doing it.  Prepared statements prevent the query
manipulation in the preceding example.

Если вы используете данные для указания имен столбцов или таблиц, лучше
всего разрешить только предопределенный набор значений:
 
```php
function actionList($orderBy = null)
{
    if (!in_array($orderBy, ['name', 'status'])) {
        throw new \InvalidArgumentException('Only name and status are allowed to order by.');
    }
    
    // ...
}
```

Дополнительная информация по теме:

- <https://owasp.org/www-community/attacks/SQL_Injection>


## Как избежать XSS

Cross-site scripting (XSS) can occur if an application sends HTML to the browser without escaping user input.
For example, a user might enter `<script>alert('Hello!');</script>` as a name in place of `Alexander`.
On every page that displays the name without escaping it, the browser runs the JavaScript
`alert('Hello!');` and displays an alert.
Depending on the website, a malicious script could send messages in your name or even perform bank transactions.

В Yii избежать XSS легко. Существует два варианта:

1. Вы хотите вывести данные в виде обычного текста.
2. Вы хотите вывести данные в виде HTML.

Если вам нужно вывести простой текст, то экранировать лучше следующим
образом:


```php
<?= \Yiisoft\Html\Html::encode($username) ?>
```

Если нужно вывести HTML, вам лучше воспользоваться
[HtmlPurifier](https://github.com/ezyang/htmlpurifier).
Обратите внимание, что обработка с помощью HtmlPurifier довольно тяжела,
поэтому рассмотрите возможность использования кеширования.

Дополнительная информация по теме:

- <https://owasp.org/www-community/attacks/xss/>


## Как избежать CSRF

CSRF stands for cross-site request forgery. Many applications assume that
users initiate every request their browsers send. That assumption can be
false.

For example, a GET request to `/logout` on `an.example.com` logs the user out. This works as intended when
the user requests it. Now suppose someone posts `<img src="http://an.example.com/logout">` on a forum the user visits.
The browser uses GET to request both images and pages. When the user opens the page with the `<img>` tag,
the browser requests that URL and logs the user out of `an.example.com`.

That's the basic idea of how a CSRF attack works. One can say that logging out a user isn't a serious thing.
However, this was just an example.
There are many more things one could do using this approach.
For example, triggering payments or changing data. Imagine that some website has a URL
`http://an.example.com/purse/transfer?to=anotherUser&amount=2000`. A GET request to this URL transfers $2,000
from an authorized user account to user `anotherUser`.
You know that the browser will always send a GET request to load an image,
so you can change the code to accept only POST requests on that URL.
Unfortunately, this won't save you, because an attacker
can put some JavaScript code instead of `<img>` tag, which allows sending POST requests to that URL as well.

По этой причине Yii применяет дополнительные механизмы защиты от CSRF-атак.

Для того чтобы избежать CSRF вы должны всегда:

1. Следовать спецификации HTTP. Например, GET-запрос не должен менять
   состояние приложения.
    Дополнительные сведения см. в
   [RFC2616](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html).
2. Держите защиту CSRF в Yii включенной.

Yii has CSRF protection via `Yiisoft\Csrf\CsrfTokenMiddleware` from the
[`yiisoft/csrf`](https://github.com/yiisoft/csrf) package.  Make sure it's
in your application middleware stack. For AJAX/SPA backends that use
cookie-based authentication, the same package provides
`Yiisoft\Csrf\CsrfHeaderMiddleware`. This alternative uses custom request
headers and the CORS preflight mechanism in place of a token in the form.

Дополнительная информация по теме:

- <https://owasp.org/www-community/attacks/csrf>
- <https://owasp.org/www-community/SameSite>


## Как избежать нежелательного доступа к файлам

By default, the web server's document root should point to the `public`
directory that contains `index.php`.  Some shared hosting providers prevent
you from setting the document root. In that case, your code, configuration
files, and logs may all end up in the document root.

Если это так, то нужно запретить доступ ко всему, кроме директории `web`.
Если на вашем хостинге такое невозможно, рассмотрите возможность смены
хостинга.


## Как избежать вывода отладочной информации и инструментов в боевом окружении

In debug mode, Yii shows detailed error messages that help during
development.  These messages can also reveal the database structure,
configuration values, and parts of your code to an attacker.

Вы никогда не должны оставлять Debug панель или Gii доступной для всех в
боевом окружении. Это может быть использовано
для получения информации о структуре базы данных или коде, может позволить
заменить файлы, генерируемые Gii автоматически.

Следует избегать включения в боевом окружении панели отладки, если только в
этом нет острой необходимости.
Она раскрывает всё приложение и детали конфигурации. Если вам всё-таки нужно
запустить панель отладки, проверьте дважды,
что доступ ограничен только вашими IP-адресами.

Дополнительная информация по теме:

- <https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html>
- <https://owasp.org/www-project-top-ten/>


## Использование безопасного подключения через TLS

Some Yii features rely on cookies, PHP sessions, or both. A compromised
connection can put these features at risk.  You can reduce the risk by
securing the connection with TLS (often called
[SSL](https://en.wikipedia.org/wiki/Transport_Layer_Security)).

Сегодня любой желающий может бесплатно получить SSL-сертификат и
автоматически обновлять его благодаря [Let's
Encrypt](https://letsencrypt.org/).

## Безопасная конфигурация сервера

Consider the following risks when you configure a server to host a Yii
website.  This list isn't exhaustive. Your setup may require additional
security settings.

### Как избежать атаки типа `Host`-header

If your web server serves the same site for every `Host` header value, you
cannot rely on that value.  The user sending the HTTP request [can supply a
false
value](https://www.acunetix.com/vulnerabilities/web/host-header-attack).  In
such situations, you should fix your webserver configuration to serve the
site only for specified host names.

Дополнительные сведения о конфигурации сервера смотрите в документации
вашего веб-сервера:

- Apache 2:
  <https://httpd.apache.org/docs/trunk/vhosts/examples.html#defaultallports>
- Nginx:
  <https://www.nginx.com/resources/wiki/start/topics/examples/server_blocks/>

### Настройка проверки SSL-сертификата

Существует типичное заблуждение о том, как решить проблемы с проверкой
сертификата SSL, например:

```
cURL error 60: SSL certificate problem: unable to get local issuer certificate
```

или

```
stream_socket_enable_crypto(): SSL operation failed with code 1. OpenSSL Error messages: error:1416F086:SSL routines:tls_process_server_certificate:certificate verify failed
```

Many sources wrongly suggest disabling SSL peer verification.  That
shouldn't be ever done since it enables man-in-the middle type of attacks.
Configure PHP properly instead.

1. Скачайте файл
   [https://curl.haxx.se/ca/cacert.pem](https://curl.haxx.se/ca/cacert.pem).
2. Добавьте в свой php.ini следующее:
  ```
  openssl.cafile="/path/to/cacert.pem"
  curl.cainfo="/path/to/cacert.pem".
  ```

Обратите внимание, что вам следует поддерживать файл в актуальном состоянии.

## Ссылки

- [OWASP top 10](https://owasp.org/Top10/)
- [The Basics of Web Application
  Security](https://martinfowler.com/articles/web-security-basics.html)
  Мартина Фаулера
- [Руководство по PHP:
  безопасность](https://www.php.net/manual/en/security.php)
- [Раздел "Информационная безопасность" на
  STackExchange](https://security.stackexchange.com/)

