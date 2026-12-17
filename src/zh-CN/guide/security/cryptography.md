# 加密

在本节中，我们将回顾以下安全方面：

- 生成随机数据
- 加密和解密
- 确认数据完整性

要使用这些功能，您需要安装 `yiisoft/security` 包：

```
composer install yiisoft/security
```

## 生成伪随机数据

Pseudorandom data are useful in many situations. For example, to reset a
password by email, generate a token, save it in the database, and email it
to the user. The token lets the user prove ownership of the account.  Choose
a unique token that's hard to guess. Otherwise, an attacker could predict
its value and reset the user's password.

`\Yiisoft\Security\Random` makes generating pseudorandom data simple:

```php
$key = \Yiisoft\Security\Random::string(42);
```

上面的代码将为您提供一个由 42 个字符组成的随机字符串。

如果您需要字节或整数，请直接使用 PHP 函数：

- 使用 `random_bytes()` 生成字节。请注意，输出可能不是 ASCII。
- `random_int()` 用于整数。

## 加密和解密

Yii provides convenient helper functions to encrypt and decrypt data using a
secret key.  The encryption function protects the data so that only someone
with the secret key can decrypt it.  For example, suppose you want to store
information in a database.  Only the user with the secret key should be able
to read it, even if someone compromises the database.

```php
$encryptedData = (new \Yiisoft\Security\Crypt())->encryptByPassword($data, $password);

// save data to a database or another storage
saveData($encryptedData);
```

解密它：

```php
// collect encrypted data from a database or another storage
$encryptedData = getEncryptedData();

$data = (new \Yiisoft\Security\Crypt())->decryptByPassword($encryptedData, $password);
```

您可以使用密钥而不是密码：

```php
$encryptedData = (new \Yiisoft\Security\Crypt())->encryptByKey($data, $key);

// save data to a database or another storage
saveData($encryptedData);
```

解密它：

```php
// collect encrypted data from a database or another storage
$encryptedData = getEncryptedData();

$data = (new \Yiisoft\Security\Crypt())->decryptByKey($encryptedData, $key);
```

## 确认数据完整性

You may need to check whether a third party has tampered with your data or
whether corruption has occurred.  Yii provides MAC signing to verify data
integrity.

`$key` 应该在发送端和接收端都存在。在发送端：

```php
$signedMessage = (new \Yiisoft\Security\Mac())->sign($message, $key);

sendMessage($signedMessage);
```

在接收端：

```php
$signedMessage = receiveMessage($signedMessage);

try {
    $message = (new \Yiisoft\Security\Mac())->getMessage($signedMessage, $key);
} catch (\Yiisoft\Security\DataIsTamperedException $e) {
    // data is tampered
}
```

## 掩码令牌长度

Masking helps mitigate BREACH attacks. A random mask gives the token a
unique representation on each request.

要掩码令牌：

```php
$maskedToken = \Yiisoft\Security\TokenMask::apply($token);
```

要从掩码中获取原始值：

```php
$token = \Yiisoft\Security\TokenMask::remove($maskedToken);
```
