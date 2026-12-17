# Criptografia

Nesta seção, vamos ver os seguintes aspectos de segurança:

- Geração de dados aleatórios
- Cifrar e decifrar dados
- Confirmação da integridade dos dados

Para usar esses recursos, você precisa instalar o pacote `yiisoft/security`:

```
composer install yiisoft/security
```

## Geração de dados pseudoaleatórios

Pseudorandom data are useful in many situations. For example, to reset a
password by email, generate a token, save it in the database, and email it
to the user. The token lets the user prove ownership of the account.  Choose
a unique token that's hard to guess. Otherwise, an attacker could predict
its value and reset the user's password.

`\Yiisoft\Security\Random` torna simples gerar dados pseudoaleatórios:

```php
$key = \Yiisoft\Security\Random::string(42);
```

O código acima gera uma string aleatória com 42 caracteres.

Se você precisar de bytes ou inteiros, use as funções do PHP diretamente:

- `random_bytes()` para bytes. Note que a saída pode não ser ASCII.
- `random_int()` para inteiros.

## Cifrar e decifrar dados

Yii provides convenient helper functions to encrypt and decrypt data using a
secret key.  The encryption function protects the data so that only someone
with the secret key can decrypt it.  For example, suppose you want to store
information in a database.  Only the user with the secret key should be able
to read it, even if someone compromises the database.

```php
$encryptedData = (new \Yiisoft\Security\Crypt())->encryptByPassword($data, $password);

// salve os dados em um banco de dados ou outro armazenamento
saveData($encryptedData);
```

Para decifrar:

```php
// obtenha os dados cifrados de um banco de dados ou outro armazenamento
$encryptedData = getEncryptedData();

$data = (new \Yiisoft\Security\Crypt())->decryptByPassword($encryptedData, $password);
```

Você pode usar uma chave em vez de uma senha:

```php
$encryptedData = (new \Yiisoft\Security\Crypt())->encryptByKey($data, $key);

// salve os dados em um banco de dados ou outro armazenamento
saveData($encryptedData);
```

Para decifrar:

```php
// obtenha os dados cifrados de um banco de dados ou outro armazenamento
$encryptedData = getEncryptedData();

$data = (new \Yiisoft\Security\Crypt())->decryptByKey($encryptedData, $key);
```

## Confirmação da integridade dos dados

You may need to check whether a third party has tampered with your data or
whether corruption has occurred.  Yii provides MAC signing to verify data
integrity.

A `$key` deve estar presente tanto no lado que envia quanto no que
recebe. No lado que envia:

```php
$signedMessage = (new \Yiisoft\Security\Mac())->sign($message, $key);

sendMessage($signedMessage);
```

No lado que recebe:

```php
$signedMessage = receiveMessage($signedMessage);

try {
    $message = (new \Yiisoft\Security\Mac())->getMessage($signedMessage, $key);
} catch (\Yiisoft\Security\DataIsTamperedException $e) {
    // os dados foram adulterados
}
```

## Mascaramento do comprimento do token

Masking helps mitigate BREACH attacks. A random mask gives the token a
unique representation on each request.

Para mascarar um token:

```php
$maskedToken = \Yiisoft\Security\TokenMask::apply($token);
```

Para obter o valor original a partir do mascarado:

```php
$token = \Yiisoft\Security\TokenMask::remove($maskedToken);
```
