# Trusted request

With a single web server, Yii can retrieve the host and the user's IP
address without extra configuration.  Behind a reverse proxy, the proxy is
the direct client. It passes the user's IP address in a request header.  You
need to configure Yii to retrieve this information.

You shouldn't blindly trust headers provided by proxies unless you
explicitly trust the proxy.  Yii supports configuring trusted proxies via
the `Yiisoft\Yii\Web\Middleware\TrustedHostsNetworkResolver`.  You should
add it to [middleware stack](../structure/middleware.md).

The following example configures requests for an application behind several
reverse proxies in the `10.0.2.0/24` IP network.

```php
/** @var \Yiisoft\Yii\Web\Middleware\TrustedHostsNetworkResolver $trustedHostsNetworkResolver */
$trustedHostsNetworkResolver = $trustedHostsNetworkResolver->withAddedTrustedHosts(['1.0.2.0/24']);
```

The proxy sends the IP in the `X-Forwarded-For` header by default, and the
protocol (`http` or `https`) is in `X-Forwarded-Proto`.

In case your proxies are using different headers, you can use the request
configuration to adjust these, e.g.:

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
