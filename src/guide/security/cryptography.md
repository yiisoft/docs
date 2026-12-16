# Cryptography

In this section, we'll review the following security aspects:

- Generating random data
- Encryption and Decryption
- Confirming Data Integrity

To use these features, you need to install `yiisoft/security` package:

```
composer install yiisoft/security
```

## Generating pseudorandom data

Pseudorandom data are useful in many situations. For example, to reset a password by email, generate a token,
save it in the database, and email it to the user. The token lets the user prove ownership of the account.
Choose a unique token that's hard to guess. Otherwise, an attacker could predict its value and reset the user's
password.

`\Yiisoft\Security\Random` makes generating pseudorandom data simple:

```php
$key = \Yiisoft\Security\Random::string(42);
```

The code above would give you a random string consisting of 42 characters.

If you need bytes or integers, use PHP functions directly:

- `random_bytes()` for bytes. Note that the output may not be ASCII.
- `random_int()` for integers.

## Encryption and decryption

Yii provides convenient helper functions to encrypt and decrypt data using a secret key.
The data is passed through the encryption function so that only the person who has the secret key will be able
to decrypt it.
For example, suppose you want to store information in a database.
Only the user with the secret key should be able to read it, even if someone compromises the database.

```php
$encryptedData = (new \Yiisoft\Security\Crypt())->encryptByPassword($data, $password);

// save data to a database or another storage
saveData($encryptedData);
```

Decrypting it:

```php
// collect encrypted data from a database or another storage
$encryptedData = getEncryptedData();

$data = (new \Yiisoft\Security\Crypt())->decryptByPassword($encryptedData, $password);
```

You could use a key instead of a password:

```php
$encryptedData = (new \Yiisoft\Security\Crypt())->encryptByKey($data, $key);

// save data to a database or another storage
saveData($encryptedData);
```

Decrypting it:

```php
// collect encrypted data from a database or another storage
$encryptedData = getEncryptedData();

$data = (new \Yiisoft\Security\Crypt())->decryptByKey($encryptedData, $key);
```

## Confirming data integrity

There are situations in which you need to verify that your data hasn't been tampered with by a third party or even
corrupted in some way. Yii provides a way to confirm data integrity by MAC signing.

The `$key` should be present at both sending and receiving sides. On the sending side:

```php
$signedMessage = (new \Yiisoft\Security\Mac())->sign($message, $key);

sendMessage($signedMessage);
```

On the receiving side:

```php
$signedMessage = receiveMessage($signedMessage);

try {
    $message = (new \Yiisoft\Security\Mac())->getMessage($signedMessage, $key);
} catch (\Yiisoft\Security\DataIsTamperedException $e) {
    // data is tampered
}
```

## Masking token length

Masking helps mitigate BREACH attacks. A random mask gives the token a unique representation on each request.

To mask a token:

```php
$maskedToken = \Yiisoft\Security\TokenMask::apply($token);
```

To get the original value from the masked one:

```php
$token = \Yiisoft\Security\TokenMask::remove($maskedToken);
```
