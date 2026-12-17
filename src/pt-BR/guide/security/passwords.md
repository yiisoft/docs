# Trabalhando com senhas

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

Para usá-lo, primeiro instale o pacote:

```
composer require yiisoft/security
```

Hash and store the password when the user first provides it, for example
during registration.


```php
$hash = (new PasswordHasher())->hash($password);

// salve o hash em um banco de dados ou outro armazenamento
saveHash($hash); 
```

When a user attempts to log in, you must verify the submitted password
against the hash you stored earlier.


```php
// obtenha o hash de um banco de dados ou outro armazenamento
$hash = getHash();

if ((new PasswordHasher())->validate($password, $hash)) {
    // tudo certo, fazendo login do usuário
} else {
    // senha incorreta
}
```
