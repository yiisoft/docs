# 安全最佳实践

Below, we'll review common security principles and describe how to avoid
threats when developing applications using Yii.  Most of these principles
apply to web and software development in general. Follow the links for
further reading.


## 基本原则

Two main security principles apply to every application.

1. 过滤输入。
2. 转义输出。


### 过滤输入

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

在 Yii 中，您很可能会使用表单验证来进行类似的检查。

有关该主题的进一步阅读：

- <https://owasp.org/www-community/vulnerabilities/Improper_Data_Validation>
- <https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html>


### 转义输出

转义输出意味着，根据您使用数据的上下文，
您应该在其前面加上特殊字符以消除其特殊含义。
在 HTML 上下文中，您应该转义 `<`、`>` 和类似的特殊字符。
在 JavaScript 或 SQL 的上下文中，它将是一组不同的字符。
由于手动转义容易出错，Yii 提供了各种工具来在不同上下文中执行转义。

有关该主题的进一步阅读：

- <https://owasp.org/www-community/attacks/Command_Injection>
- <https://owasp.org/www-community/attacks/Code_Injection>
- <https://owasp.org/www-community/attacks/xss/>


## 避免 SQL 注入

SQL 注入发生在您通过连接未转义的字符串来形成查询文本时，如下所示：

```php
$username = $_GET['username'];
$sql = "SELECT * FROM user WHERE username = '$username'";
```

攻击者可以给您的应用程序提供类似 `'; DROP TABLE user; --` 的内容，而不是提供正确的用户名。结果 SQL 将如下所示：

```sql
SELECT * FROM user WHERE username = ''; DROP TABLE user; --'
```

This valid query searches for users with an empty username and then drops
the `user` table.  That will likely break the website and cause data
loss. Make sure you have regular backups.

Make sure to either use PDO prepared statements directly or ensure that the
library you prefer is doing it.  Prepared statements prevent the query
manipulation in the preceding example.

如果您使用数据来指定列名或表名，最好的做法是只允许预定义的值集：
 
```php
function actionList($orderBy = null)
{
    if (!in_array($orderBy, ['name', 'status'])) {
        throw new \InvalidArgumentException('Only name and status are allowed to order by.');
    }
    
    // ...
}
```

有关该主题的进一步阅读：

- <https://owasp.org/www-community/attacks/SQL_Injection>


## 避免 XSS

Cross-site scripting (XSS) can occur if an application sends HTML to the browser without escaping user input.
For example, a user might enter `<script>alert('Hello!');</script>` as a name in place of `Alexander`.
On every page that displays the name without escaping it, the browser runs the JavaScript
`alert('Hello!');` and displays an alert.
Depending on the website, a malicious script could send messages in your name or even perform bank transactions.

在 Yii 中避免 XSS 非常容易。有两种情况：

1. 您想将数据输出为纯文本。
2. 您想将数据输出为 HTML。

如果您只需要纯文本，那么转义就像下面这样简单：


```php
<?= \Yiisoft\Html\Html::encode($username) ?>
```

如果它应该是 HTML，您可以从 [HtmlPurifier](https://github.com/ezyang/htmlpurifier)
获得一些帮助。请注意，HtmlPurifier 处理相当繁重，因此请考虑添加缓存。

有关该主题的进一步阅读：

- <https://owasp.org/www-community/attacks/xss/>


## 避免 CSRF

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

因此，Yii 应用额外的机制来防止 CSRF 攻击。

为了避免 CSRF，您应该始终：

1. 遵循 HTTP 规范。GET 不应该改变应用程序状态。有关更多详细信息，请参阅
   [RFC2616](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)。
2. 保持 Yii CSRF 保护启用。

Yii has CSRF protection via `Yiisoft\Csrf\CsrfTokenMiddleware` from the
[`yiisoft/csrf`](https://github.com/yiisoft/csrf) package.  Make sure it's
in your application middleware stack. For AJAX/SPA backends that use
cookie-based authentication, the same package provides
`Yiisoft\Csrf\CsrfHeaderMiddleware`. This alternative uses custom request
headers and the CORS preflight mechanism in place of a token in the form.

有关该主题的进一步阅读：

- <https://owasp.org/www-community/attacks/csrf>
- <https://owasp.org/www-community/SameSite>


## 避免文件暴露

By default, the web server's document root should point to the `public`
directory that contains `index.php`.  Some shared hosting providers prevent
you from setting the document root. In that case, your code, configuration
files, and logs may all end up in the document root.

如果是这样，请记住拒绝访问除 `web` 之外的所有内容。如果不可能，请考虑在其他地方托管您的应用程序。


## 避免在生产环境中使用调试信息和工具

In debug mode, Yii shows detailed error messages that help during
development.  These messages can also reveal the database structure,
configuration values, and parts of your code to an attacker.

永远不要在调试器或 Gii 可供所有人访问的情况下运行生产应用程序。有人可以使用它来获取有关数据库结构、代码的信息，并简单地用 Gii
生成的内容重写代码。

除非必要，否则应避免在生产环境中使用调试工具栏。它会暴露所有可能的应用程序和配置详细信息。如果您绝对需要它，请仔细检查您是否仅限制对您的 IP 的访问。

有关该主题的进一步阅读：

- <https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html>
- <https://owasp.org/www-project-top-ten/>


## 通过 TLS 使用安全连接

Some Yii features rely on cookies, PHP sessions, or both. A compromised
connection can put these features at risk.  You can reduce the risk by
securing the connection with TLS (often called
[SSL](https://en.wikipedia.org/wiki/Transport_Layer_Security)).

如今，任何人都可以免费获得证书并自动更新它，这要归功于 [Let's Encrypt](https://letsencrypt.org/)。

## 安全的服务器配置

Consider the following risks when you configure a server to host a Yii
website.  This list isn't exhaustive. Your setup may require additional
security settings.

### 避免 `Host` 头攻击

If your web server serves the same site for every `Host` header value, you
cannot rely on that value.  The user sending the HTTP request [can supply a
false
value](https://www.acunetix.com/vulnerabilities/web/host-header-attack).  In
such situations, you should fix your webserver configuration to serve the
site only for specified host names.

有关服务器配置的更多信息，请参阅您的 Web 服务器的文档：

- Apache 2:
  <https://httpd.apache.org/docs/trunk/vhosts/examples.html#defaultallports>
- Nginx:
  <https://www.nginx.com/resources/wiki/start/topics/examples/server_blocks/>

### 配置 SSL 对等验证

关于如何解决 SSL 证书验证问题存在一个典型的误解，例如：

```
cURL error 60: SSL certificate problem: unable to get local issuer certificate
```

或

```
stream_socket_enable_crypto(): SSL operation failed with code 1. OpenSSL Error messages: error:1416F086:SSL routines:tls_process_server_certificate:certificate verify failed
```

Many sources wrongly suggest disabling SSL peer verification.  That
shouldn't be ever done since it enables man-in-the middle type of attacks.
Configure PHP properly instead.

1. 下载
   [https://curl.haxx.se/ca/cacert.pem](https://curl.haxx.se/ca/cacert.pem)。
2. 将以下内容添加到您的 php.ini：
  ```
  openssl.cafile="/path/to/cacert.pem"
  curl.cainfo="/path/to/cacert.pem".
  ```

请注意，您应该保持文件最新。

## 参考资料

- [OWASP top 10](https://owasp.org/Top10/)
- [The Basics of Web Application
  Security](https://martinfowler.com/articles/web-security-basics.html) by
  Martin Fowler
- [PHP manual: security](https://www.php.net/manual/en/security.php)
- [Information security at
  STackExchange](https://security.stackexchange.com/)

