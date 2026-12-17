# Requisição confiável

With a single web server, Yii can retrieve the host and the user's IP
address without extra configuration.  Behind a reverse proxy, the proxy is
the direct client. It passes the user's IP address in a request header.  You
need to configure Yii to retrieve this information.

Você não deve confiar cegamente nos headers fornecidos por proxies, a menos
que confie explicitamente no proxy.  O Yii permite configurar proxies
confiáveis via `Yiisoft\Yii\Web\Middleware\TrustedHostsNetworkResolver`.
Você deve adicioná-lo à [pilha de middlewares](../structure/middleware.md).

The following example configures requests for an application behind several
reverse proxies in the `10.0.2.0/24` IP network.

```php
/** @var \Yiisoft\Yii\Web\Middleware\TrustedHostsNetworkResolver $trustedHostsNetworkResolver */
$trustedHostsNetworkResolver = $trustedHostsNetworkResolver->withAddedTrustedHosts(['1.0.2.0/24']);
```

Por padrão, o proxy envia o IP no header `X-Forwarded-For` e o protocolo
(`http` ou `https`) em `X-Forwarded-Proto`.

Caso seus proxies usem headers diferentes, você pode ajustá-los na
configuração da requisição, por exemplo:

```php
/** @var \Yiisoft\Yii\Web\Middleware\TrustedHostsNetworkResolver $trustedHostsNetworkResolver */
$trustedHostsNetworkResolver = $trustedHostsNetworkResolver
    ->withAddedTrustedHosts(
        ['1.0.2.0/24'],
        ['X-ProxyUser-Ip'],
        ['Front-End-Https'],
        [],
        [],
        ['X-Proxy-User-Ip']
    );
```

With this configuration, Yii reads the user's IP address from
`X-ProxyUser-Ip` and the protocol from `Front-End-Https`.
