# Configurando servidores web: NGINX Unit e FreeUnit

Run Yii-based apps using [NGINX Unit](https://unit.nginx.org/) with a PHP
language module.  [FreeUnit](https://github.com/freeunitorg/freeunit), a
community LTS fork of Unit, uses the same configuration format.  With
FreeUnit Docker images, such as
`ghcr.io/freeunitorg/freeunit:latest-php8.5`, put the configuration in
`/var/lib/unit/config.json`.

Aqui está um exemplo de configuração.

```json
{
    "listeners": {
        "*:80": {
            "pass": "routes"
        }
    },

    "routes": [
        {
            "match": {
                "uri": [
                    "!/assets/*",
                    "*.php",
                    "*.php/*"
                ]
            },

            "action": {
                "pass": "applications/yii/direct"
            }
        },
        {
            "action": {
                "share": "/path/to/app/public$uri",
                "fallback": {
                    "pass": "applications/yii/index"
                }
            }
        }
    ],

    "applications": {
        "yii": {
            "type": "php",
            "targets": {
                "direct": {
                    "root": "/path/to/app/public/"
                },

                "index": {
                    "root": "/path/to/app/public/",
                    "script": "index.php"
                }
            }
        }
    }
}
```

Você também pode [configurar](https://unit.nginx.org/configuration/#php) o
ambiente PHP ou fornecer um `php.ini` personalizado na mesma configuração.

Como os templates de aplicação do Yii3 usam variáveis de ambiente, você pode
defini-las em `applications.yii.environment`.  Em produção, lembre-se de
definir `APP_ENV` como `prod`.

Veja [logs da aplicação](general.md#logs-da-aplicacao) para a configuração
de logs.
