# 可信请求

With a single web server, Yii can retrieve the host and the user's IP
address without extra configuration.  Behind a reverse proxy, the proxy is
the direct client. It passes the user's IP address in a request header.  You
need to configure Yii to retrieve this information.

除非您明确信任代理，否则不应盲目信任代理提供的标头。Yii 支持通过
`Yiisoft\Yii\Web\Middleware\TrustedHostsNetworkResolver`
配置可信代理。您应该将其添加到[中间件堆栈](../structure/middleware.md)。

The following example configures requests for an application behind several
reverse proxies in the `10.0.2.0/24` IP network.

```php
/** @var \Yiisoft\Yii\Web\Middleware\TrustedHostsNetworkResolver $trustedHostsNetworkResolver */
$trustedHostsNetworkResolver = $trustedHostsNetworkResolver->withAddedTrustedHosts(['1.0.2.0/24']);
```

代理默认在 `X-Forwarded-For` 标头中发送 IP，协议（`http` 或 `https`）在 `X-Forwarded-Proto`
中。

如果您的代理使用不同的标头，您可以使用请求配置来调整这些，例如：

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
