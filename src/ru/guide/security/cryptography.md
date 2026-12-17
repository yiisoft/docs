# Криптография

В этом разделе мы рассмотрим следующие аспекты безопасности:

- Генерация случайных данных
- Шифрование и расшифровка
- Проверка целостности данных

Для использования этих функций, вам нужно установить пакет
`yiisoft/security`:

```
composer install yiisoft/security
```

## Генерация псевдослучайных данных

Pseudorandom data are useful in many situations. For example, to reset a
password by email, generate a token, save it in the database, and email it
to the user. The token lets the user prove ownership of the account.  Choose
a unique token that's hard to guess. Otherwise, an attacker could predict
its value and reset the user's password.

Класс `\Yiisoft\Security\Random` делает генерацию псевдослучайных данных
простой:

```php
$key = \Yiisoft\Security\Random::string(42);
```

Код выше даст вам случайную строку, включающую 42 символа.

Если вам нужны байты или целые числа, напрямую используйте функции PHP:

- `random_bytes()` для генерации байт. Обратите внимание, что вывод может
  быть не ASCII.
- `random_int()` для генерации целых чисел.

## Шифрование и расшифровка

Yii provides convenient helper functions to encrypt and decrypt data using a
secret key.  The encryption function protects the data so that only someone
with the secret key can decrypt it.  For example, suppose you want to store
information in a database.  Only the user with the secret key should be able
to read it, even if someone compromises the database.

```php
$encryptedData = (new \Yiisoft\Security\Crypt())->encryptByPassword($data, $password);

// сохранение данных в базу данных или другое хранилище
saveData($encryptedData);
```

Расшифровка:

```php
// получение зашифрованных данных из базы данных или другого хранилища
$encryptedData = getEncryptedData();

$data = (new \Yiisoft\Security\Crypt())->decryptByPassword($encryptedData, $password);
```

Вы можете использовать ключ вместо пароля:

```php
$encryptedData = (new \Yiisoft\Security\Crypt())->encryptByKey($data, $key);

// сохранение данных в базу данных или другое хранилище
saveData($encryptedData);
```

Расшифровка:

```php
// получение зашифрованных данных из базы данных или другого хранилища
$encryptedData = getEncryptedData();

$data = (new \Yiisoft\Security\Crypt())->decryptByKey($encryptedData, $key);
```

## Проверка целостности данных

You may need to check whether a third party has tampered with your data or
whether corruption has occurred.  Yii provides MAC signing to verify data
integrity.

Ключ `$key` должен присутствовать как на отправляющей, так и на принимающей
стороне. На отправляющей стороне:

```php
$signedMessage = (new \Yiisoft\Security\Mac())->sign($message, $key);

sendMessage($signedMessage);
```

На принимающей стороне:

```php
$signedMessage = receiveMessage($signedMessage);

try {
    $message = (new \Yiisoft\Security\Mac())->getMessage($signedMessage, $key);
} catch (\Yiisoft\Security\DataIsTamperedException $e) {
    // данные подделаны
}
```

## Маскировка длины токена

Masking helps mitigate BREACH attacks. A random mask gives the token a
unique representation on each request.

Для маскировки токена:

```php
$maskedToken = \Yiisoft\Security\TokenMask::apply($token);
```

Получить исходное значение из замаскированного:

```php
$token = \Yiisoft\Security\TokenMask::remove($maskedToken);
```
