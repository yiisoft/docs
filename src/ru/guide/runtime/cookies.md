# Cookies

Cookies are for persisting data between requests by sending it to the client
browser using HTTP headers.  The client sends data back to the server in
request headers. Thus, cookies are handy to store small amounts of data,
such as tokens or flags.

## Reading cookies

You could obtain Cookie values from server request that's available as route
handler (such as controller action) argument:

```php
private function actionProfile(\Psr\Http\Message\ServerRequestInterface $request)
{
    $cookieValues = $request->getCookieParams();
    $cookieValue = $cookieValues['cookieName'] ?? null;
    // ...
}
```

You can read cookie values directly from the server request or use
`\Yiisoft\RequestProvider\RequestCookieProvider` from the
[yiisoft/request-provider](https://github.com/yiisoft/request-provider)
package.  The provider offers a more structured way to handle cookies that
can make your code simpler and easier to read.

Here’s an example of how to work with cookies using the
`\Yiisoft\RequestProvider\RequestCookieProvider`:

```php
final readonly class MyService
{
    public function __construct(
        private \Yiisoft\RequestProvider\RequestCookieProvider $cookies
    ) {}

    public function go(): void
    {
        // Check if a specific cookie exists
        if ($this->cookies->has('foo')) {
            // Retrieve the value of the cookie
            $fooValue = $this->cookies->get('foo');
            // Do something with the cookie value
        }

        // Retrieve another cookie value
        $barValue = $this->cookies->get('bar');
        // Do something with the bar cookie value
    }
}

## Sending cookies

Since sending cookies is, in fact, sending a header but since forming the header isn't trivial, there is
`\Yiisoft\Cookies\Cookie` class to help with it:

```php
$cookie = (new \Yiisoft\Cookies\Cookie('cookieName', 'value'))
    ->withPath('/')
    ->withDomain('yiiframework.com')
    ->withHttpOnly(true)
    ->withSecure(true)
    ->withSameSite(\Yiisoft\Cookies\Cookie::SAME_SITE_STRICT)
    ->withMaxAge(new \DateInterval('P7D'));

return $cookie->addToResponse($response);
```

After forming a cookie call `addToResponse()` passing an instance of
`\Psr\Http\Message\ResponseInterface` to add corresponding HTTP headers to
it.

## Signing and encrypting cookies

To prevent the substitution of the cookie value, the package provides two
implementations:

`Yiisoft\Cookies\CookieSigner` - signs each cookie with a unique prefix hash
based on the value of the cookie and a secret key.
`Yiisoft\Cookies\CookieEncryptor` - encrypts each cookie with a secret key.

Encryption is more secure than signing but has lower performance.

```php
$cookie = new \Yiisoft\Cookies\Cookie('identity', 'identityValue');

// The secret key used to sign and validate cookies.
$key = '0my1xVkjCJnD_q1yr6lUxcAdpDlTMwiU';

$signer = new \Yiisoft\Cookies\CookieSigner($key);
$encryptor = new \Yiisoft\Cookies\CookieEncryptor($key);

$signedCookie = $signer->sign($cookie);
$encryptedCookie = $encryptor->encrypt($cookie);
```

To validate and get back the pure value, use the `validate()` and
`decrypt()` method.

```php
$cookie = $signer->validate($signedCookie);
$cookie = $encryptor->decrypt($encryptedCookie);
```

These methods throw a `\RuntimeException` if someone has tampered with the
cookie value or if the value lacks the expected signature or encryption. If
you don't know which format to expect, use `isSigned()` or `isEncrypted()`
to check the format before you try to validate or decrypt the value.

```php
if ($signer->isSigned($cookie)) {
    $cookie = $signer->validate($cookie);
}

if ($encryptor->isEncrypted($cookie)) {
    $cookie = $encryptor->decrypt($cookie);
}
```

It makes sense to sign or encrypt the value of a cookie if you store
important data that a user shouldn't change.

### Automating encryption and signing

To automate the encryption/signing and decryption/validation of cookie
values, use an instance of `Yiisoft\Cookies\CookieMiddleware`, which is
[PSR-15](https://www.php-fig.org/psr/psr-15/) middleware.

This middleware provides the following features:

- Validates and decrypts the cookie parameter values from the request.
- Removes the cookie parameter from the request if it detects tampering and
  logs the incident.
- Encrypts/signs cookie values and replaces their clean values in the
  `Set-Cookie` headers in the response.

Pass an array of settings to the middleware constructor to specify which
cookie values to encrypt or sign.  Use cookie name patterns as keys and
either `CookieMiddleware::ENCRYPT` or `CookieMiddleware::SIGN` as values.

```php
use Yiisoft\Cookies\CookieMiddleware;

$cookiesSettings = [
    // Exact match with the name `identity`.
    'identity' => CookieMiddleware::ENCRYPT,
    // Matches any number from 1 to 9 after the underscore.
    'name_[1-9]' => CookieMiddleware::SIGN,
    // Matches any string after the prefix, including an
    // empty string, except for the delimiters "/" and "\".
    'prefix*' => CookieMiddleware::SIGN,
];
```

For more information on using the wildcard pattern, see the
[yiisoft/strings](https://github.com/yiisoft/strings#wildcardpattern-usage)
package.

Creating and using middleware:

```php
/**
 * @var \Psr\Http\Message\ServerRequestInterface $request
 * @var \Psr\Http\Server\RequestHandlerInterface $handler
 * @var \Psr\Log\LoggerInterface $logger
 */

// The secret key used to sign and validate cookies.
$key = '0my1xVkjCJnD_q1yr6lUxcAdpDlTMwiU';
$signer = new \Yiisoft\Cookies\CookieSigner($key);
$encryptor = new \Yiisoft\Cookies\CookieEncryptor($key);

$cookiesSettings = [
    'identity' => \Yiisoft\Cookies\CookieMiddleware::ENCRYPT,
    'session' => \Yiisoft\Cookies\CookieMiddleware::SIGN,
];

$middleware = new \Yiisoft\Cookies\CookieMiddleware(
    $logger
    $encryptor,
    $signer,
    $cookiesSettings,
);

// The cookie parameter values from the request are decrypted/validated.
// The cookie values are encrypted/signed and appended to the response.
$response = $middleware->process($request, $handler);
```

If the `$cookiesSettings` array is empty, the middleware neither encrypts
nor signs any cookies.

## Cookies security

You should configure each cookie to be secure. Important security settings
are:

- `httpOnly`. Setting it to `true` would prevent JavaScript to access cookie
  value.
- `secure`. If you set it to `true`, the browser sends the cookie only over
  `HTTPS` and never over `HTTP`.
- `sameSite`, if set to either `SAME_SITE_LAX` or `SAME_SITE_STRICT` would
  prevent sending a cookie in cross-site browsing context. `SAME_SITE_LAX`
  would prevent cookie sending during CSRF-prone request methods such as
  POST, PUT, and PATCH. `SAME_SITE_STRICT` would prevent cookies sending for
  all methods.
- If you need to prevent spoofing of a cookie value, sign or encrypt it to
  protect it from tampering.
