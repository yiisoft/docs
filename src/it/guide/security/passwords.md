# Working with passwords

Most developers know they shouldn't store passwords in plain text. Many
still think it's safe to hash passwords with algorithms such as `md5`,
`sha1`, or `sha256`. These algorithms once offered enough protection.
Modern hardware makes brute force attacks practical against these hashes and
even stronger ones.

Use a password hashing algorithm that resists brute force attacks.  This
helps protect passwords even if someone breaches your application.  The best
current choice is `argon2`.  Yii `yiisoft/security` package make securely
generate and verify hashes easier and ensure the best possible hashing
solution used.

To use it, you need to require the package first:

```
composer require yiisoft/security
```

Hash and store the password when the user first provides it, for example
during registration.


```php
$hash = (new PasswordHasher())->hash($password);

// save hash to a database or another storage
saveHash($hash); 
```

When a user attempts to log in, you must verify the submitted password
against the hash you stored earlier.


```php
// get hash from a database or another storage
$hash = getHash();

if ((new PasswordHasher())->validate($password, $hash)) {
    // all good, logging in user
} else {
    // wrong password
}
```
