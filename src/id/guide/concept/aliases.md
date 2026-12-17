# Aliases

Aliases let you avoid hard-coding absolute file paths or URLs in your
project.  An alias must start with `@` to distinguish it from a regular file
path or URL.  If you define an alias without a leading `@`, Yii adds the `@`
for you.

Default Yii application has some aliases pre-defined in
`config/params.php`. For example, the alias `@public` represents the web
root path. The alias `@baseUrl` represents the base URL of the current web
application.

## Defining aliases

Anda dapat mendefinisikan sebuah alias melalui `config/params.php` aplikasi:

```php
return [
    // ...
    
    'yiisoft/aliases' => [
        'aliases' => [
            // ...
        
            // an alias of a file path
            '@foo' => '/path/to/foo',
        
            // an alias of a URL
            '@bar' => 'https://www.example.com',
        
            // an alias of a concrete file that contains a \foo\Bar class 
            '@foo/Bar.php' => '/definitely/not/foo/Bar.php',
        ],
    ],
];
```

> [!NOTE]
> An alias can refer to a file or resource that doesn't exist.

Dengan alias yang telah didefinisikan, Anda dapat menurunkan alias baru
dengan menambahkan garis miring `/` diikuti satu atau beberapa segmen path.
Sebagai contoh, `@foo` adalah alias akar (root), sedangkan
`@foo/bar/file.php` adalah alias turunan.

Anda dapat mendefinisikan sebuah alias menggunakan alias lain (baik alias
akar maupun turunan):

```php
'@foobar' => '@foo/bar',
```

The `yiisoft/aliases` parameter initializes `Aliases` service from
[`yiisoft/aliases`](https://github.com/yiisoft/aliases) package.  You can
set extra aliases in runtime by using the service:

```php
use \Yiisoft\Aliases\Aliases;

public function actionIndex(Aliases $aliases)
{
    $aliases->set('@uploads', '@root/uploads');
}
```

## Using aliases in configuration

Disarankan untuk me-resolve alias pada level konfigurasi, sehingga service
menerima URL dan path sebagai string siap pakai:

```php
<?php

declare(strict_types=1);

use Yiisoft\Aliases\Aliases;
use Yiisoft\Cache\File\FileCache;

/* @var $params array */

return [
    FileCache::class => static fn (Aliases $aliases) => new FileCache(
        $aliases->get($params['yiisoft/cache-file']['fileCache']['path'])
    ),
];
```

## Resolving aliases

Anda dapat menggunakan layanan `Aliases`:

```php
use \Yiisoft\Aliases\Aliases;

public function actionIndex(Aliases $aliases)
{
    $foo = $aliases->get('@foo'); // /path/to/foo
    $bar = $aliases->get('@bar'); // https://www.example.com
    $file = $aliases->get('@foo/bar/file.php'); // /path/to/foo/bar/file.php
}
```

To resolve a derived alias, replace its root alias with the corresponding
path or URL.

> [!NOTE]
> Metode `get()` tidak memeriksa apakah path/URL hasilnya merujuk pada file atau sumber daya yang ada.


Alias akar juga dapat berisi karakter garis miring `/`. Metode `get()` cukup
cerdas untuk menentukan bagian mana
dari sebuah alias yang merupakan alias akar, sehingga dapat menentukan path
file atau URL yang sesuai dengan benar:

```php
use \Yiisoft\Aliases\Aliases;

public function actionIndex(Aliases $aliases)
{
    $aliases->set('@foo', '/path/to/foo');
    $aliases->set('@foo/bar', '/path2/bar');

    $aliases->get('@foo/test/file.php'); // /path/to/foo/test/file.php
    $aliases->get('@foo/bar/file.php'); // /path2/bar/file.php
} 
```

Jika `@foo/bar` tidak didefinisikan sebagai alias akar, pernyataan terakhir
akan menghasilkan `/path/to/foo/bar/file.php`.


## Predefined aliases

[Aplikasi Yii](https://github.com/yiisoft/app) mendefinisikan serangkaian
alias untuk mereferensikan path file dan URL yang umum digunakan:

- `@root` - direktori dasar dari aplikasi yang sedang berjalan.
- `@assets` - direktori publik aplikasi tempat aset dipublikasikan.
- `@assetsUrl` - URL direktori dasar tempat aset dipublikasikan.
- `@baseUrl` - URL dasar aplikasi Web yang sedang berjalan. Bawaannya `/`.
- `@npm` - direktori paket Node.
- `@bower` - direktori paket bower.
- `@vendor` - direktori `vendor` milik Composer.
- `@public` - direktori publik aplikasi yang berisi `index.php`.
- `@runtime` - path runtime aplikasi yang sedang berjalan. Bawaannya
  `@root/runtime`.
- `@layout` - direktori berkas layout.
- `@resources` - directory with views, asset sources, and other resources.
- `@views` - direktori dasar template view aplikasi.
