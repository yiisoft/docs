# Boas práticas de segurança

Below, we'll review common security principles and describe how to avoid
threats when developing applications using Yii.  Most of these principles
apply to web and software development in general. Follow the links for
further reading.


## Princípios básicos

Two main security principles apply to every application.

1. Filtre a entrada.
2. Escape a saída.


### Filtre a entrada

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

No Yii, você provavelmente vai usar a validação de formulários para fazer
verificações parecidas.

Leitura adicional sobre o assunto:

- <https://owasp.org/www-community/vulnerabilities/Improper_Data_Validation>
- <https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html>


### Escape a saída

Escapar a saída significa que, dependendo do contexto em que você usa os dados,
você deve prefixá-los com caracteres especiais para anular seu significado especial.
No contexto de HTML, você deve escapar `<`, `>` e caracteres especiais semelhantes.
No contexto de JavaScript ou SQL, o conjunto de caracteres será outro.
Como escapar manualmente é propenso a erros, o Yii fornece várias ferramentas para fazer o escape em diferentes contextos.

Leitura adicional sobre o assunto:

- <https://owasp.org/www-community/attacks/Command_Injection>
- <https://owasp.org/www-community/attacks/Code_Injection>
- <https://owasp.org/www-community/attacks/xss/>


## Evitando SQL injection

SQL injection acontece quando você monta o texto de uma consulta
concatenando strings não escapadas, como a seguir:

```php
$username = $_GET['username'];
$sql = "SELECT * FROM user WHERE username = '$username'";
```

Em vez de informar um nome de usuário correto, um atacante pode passar para
sua aplicação algo como `'; DROP TABLE user; --`.  O SQL resultante será o
seguinte:

```sql
SELECT * FROM user WHERE username = ''; DROP TABLE user; --'
```

This valid query searches for users with an empty username and then drops
the `user` table.  That will likely break the website and cause data
loss. Make sure you have regular backups.

Make sure to either use PDO prepared statements directly or ensure that the
library you prefer is doing it.  Prepared statements prevent the query
manipulation in the preceding example.

Se você usa dados para especificar nomes de colunas ou de tabelas, o melhor
é permitir apenas um conjunto predefinido de valores:
 
```php
function actionList($orderBy = null)
{
    if (!in_array($orderBy, ['name', 'status'])) {
        throw new \InvalidArgumentException('Only name and status are allowed to order by.');
    }
    
    // ...
}
```

Leitura adicional sobre o assunto:

- <https://owasp.org/www-community/attacks/SQL_Injection>


## Evitando XSS

Cross-site scripting (XSS) can occur if an application sends HTML to the browser without escaping user input.
For example, a user might enter `<script>alert('Hello!');</script>` as a name in place of `Alexander`.
On every page that displays the name without escaping it, the browser runs the JavaScript
`alert('Hello!');` and displays an alert.
Depending on the website, a malicious script could send messages in your name or even perform bank transactions.

Evitar XSS no Yii é bem fácil. Há dois casos:

1. Você quer exibir os dados como texto puro.
2. Você quer exibir os dados como HTML.

Se tudo o que você precisa é de texto puro, escapar é tão simples quanto o
seguinte:


```php
<?= \Yiisoft\Html\Html::encode($username) ?>
```

Se precisar ser HTML, você pode ter a ajuda do
[HtmlPurifier](https://github.com/ezyang/htmlpurifier).  Note que o
processamento do HtmlPurifier é bem pesado, então considere usar cache.

Leitura adicional sobre o assunto:

- <https://owasp.org/www-community/attacks/xss/>


## Evitando CSRF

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

Por isso, o Yii aplica mecanismos extras para proteger contra ataques CSRF.

Para evitar CSRF, você deve sempre:

1. Seguir a especificação HTTP. GET não deve alterar o estado da aplicação.
   Veja a [RFC2616](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)
   para mais detalhes.
2. Manter a proteção CSRF do Yii ativada.

Yii has CSRF protection via `Yiisoft\Csrf\CsrfTokenMiddleware` from the
[`yiisoft/csrf`](https://github.com/yiisoft/csrf) package.  Make sure it's
in your application middleware stack. For AJAX/SPA backends that use
cookie-based authentication, the same package provides
`Yiisoft\Csrf\CsrfHeaderMiddleware`. This alternative uses custom request
headers and the CORS preflight mechanism in place of a token in the form.

Leitura adicional sobre o assunto:

- <https://owasp.org/www-community/attacks/csrf>
- <https://owasp.org/www-community/SameSite>


## Evitando a exposição de arquivos

By default, the web server's document root should point to the `public`
directory that contains `index.php`.  Some shared hosting providers prevent
you from setting the document root. In that case, your code, configuration
files, and logs may all end up in the document root.

Nesse caso, lembre-se de negar o acesso a tudo, exceto `web`.  Se isso for
impossível, considere hospedar sua aplicação em outro lugar.


## Evitando informações e ferramentas de debug em produção

In debug mode, Yii shows detailed error messages that help during
development.  These messages can also reveal the database structure,
configuration values, and parts of your code to an attacker.

Nunca rode aplicações em produção com o debugger ou o Gii acessíveis a
todos.  Alguém poderia usá-los para obter informações sobre a estrutura do
banco de dados e o código, ou simplesmente reescrever o código com o que o
Gii gera.

Evite a barra de debug em produção, a menos que seja necessário.  Ela expõe
todos os detalhes possíveis da aplicação e da configuração.  Se você
realmente precisar dela, confira duas vezes se o acesso está restrito apenas
ao seu IP.

Leitura adicional sobre o assunto:

- <https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html>
- <https://owasp.org/www-project-top-ten/>


## Usando conexão segura via TLS

Some Yii features rely on cookies, PHP sessions, or both. A compromised
connection can put these features at risk.  You can reduce the risk by
securing the connection with TLS (often called
[SSL](https://en.wikipedia.org/wiki/Transport_Layer_Security)).

Hoje em dia, qualquer pessoa pode obter um certificado de graça e renová-lo
automaticamente graças ao [Let's Encrypt](https://letsencrypt.org/).

## Configuração segura do servidor

Consider the following risks when you configure a server to host a Yii
website.  This list isn't exhaustive. Your setup may require additional
security settings.

### Evitando ataques via header `Host`

If your web server serves the same site for every `Host` header value, you
cannot rely on that value.  The user sending the HTTP request [can supply a
false
value](https://www.acunetix.com/vulnerabilities/web/host-header-attack).  In
such situations, you should fix your webserver configuration to serve the
site only for specified host names.

Para mais informações sobre a configuração do servidor, consulte a
documentação do seu servidor web:

- Apache 2:
  <https://httpd.apache.org/docs/trunk/vhosts/examples.html#defaultallports>
- Nginx:
  <https://www.nginx.com/resources/wiki/start/topics/examples/server_blocks/>

### Configurando a validação SSL do peer

Há um equívoco comum sobre como resolver problemas de validação de
certificado SSL, como:

```
cURL error 60: SSL certificate problem: unable to get local issuer certificate
```

ou

```
stream_socket_enable_crypto(): SSL operation failed with code 1. OpenSSL Error messages: error:1416F086:SSL routines:tls_process_server_certificate:certificate verify failed
```

Many sources wrongly suggest disabling SSL peer verification.  That
shouldn't be ever done since it enables man-in-the middle type of attacks.
Configure PHP properly instead.

1. Baixe
   [https://curl.haxx.se/ca/cacert.pem](https://curl.haxx.se/ca/cacert.pem).
2. Adicione o seguinte ao seu php.ini:
  ```
  openssl.cafile="/path/to/cacert.pem"
  curl.cainfo="/path/to/cacert.pem".
  ```

Note que você deve manter o arquivo atualizado.

## Referências

- [OWASP top 10](https://owasp.org/Top10/)
- [The Basics of Web Application
  Security](https://martinfowler.com/articles/web-security-basics.html), de
  Martin Fowler
- [Manual do PHP: segurança](https://www.php.net/manual/en/security.php)
- [Segurança da informação no
  StackExchange](https://security.stackexchange.com/)

