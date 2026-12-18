# Deploying Yii applications with Angie Docker Proxy

[Angie Docker Proxy](https://hub.docker.com/r/angiesoftware/proxy) is a
small reverse proxy for Docker Compose projects.  It runs in a separate
container alongside your applications and reads the Docker API through the
Docker socket.  It reads Docker labels on each application container to
match public domains to internal ports.  It generates the Angie
configuration and automatically obtains TLS certificates using ACME.

This approach is useful when you need to run several web applications on one
server and enable HTTPS for them without manually editing the reverse proxy
configuration for each domain.

In this example, we'll connect a containerized Yii application to Angie
Docker Proxy and configure automatic HTTPS.

This guide assumes that your Yii application is already packaged as a Docker
image and accepts HTTP requests on port 80. Building and configuring the
application image is outside the scope of this guide.

```mermaid
graph LR
    A[Internet] --> B[Reverse Proxy: Angie]
    B --> C[Yii application]
    B --> D[Another application]

    subgraph Docker Compose Project
        B
        C
        D
    end
```

## Что понадобится перед чтением?

- A server with a fresh Linux distribution.
- A domain name pointing to your server's IP address.
- Docker and Docker Compose.
- Open TCP ports `80` and `443`.
- SSH access to your server.
- Basic knowledge of Docker and command-line tools.

## Project structure

The example requires a single Docker Compose configuration:

```text
yii-angie-demo/
└── docker-compose.yml
```

## Configuring Docker Compose

Create `docker-compose.yml` with the following configuration. Replace:

- `admin@example.com` with your email address;
- `registry.example.com/yii-app:1.0.0` with your application image;
- `example-demo.example.com` with the domain pointing to your server.

```yaml
services:
  angie-proxy:
    image: angiesoftware/proxy:1.12.6-r1
    environment:
      - ANGIE_ACME_EMAIL=admin@example.com
      - ANGIE_PROXY_NETWORK=proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/tmp/docker.sock:ro
      - angie_acme:/var/lib/angie/acme
    networks:
      - proxy

  yii-app:
    image: registry.example.com/yii-app:1.0.0
    labels:
      angie.virtual-host: "example-demo.example.com"
      angie.virtual-port: "80"
    networks:
      - proxy

networks:
  proxy:
    name: proxy

volumes:
  angie_acme:
```

Set the labels on the application service. `angie.virtual-host` specifies
the public domain for routing and certificate issuance. `angie.virtual-port`
specifies the port inside the container (default `80`).  Only the proxy
needs to publish ports on the host.

Keep proxy settings such as `ANGIE_ACME_EMAIL` and `ANGIE_PROXY_NETWORK`
under `environment` on `angie-proxy`.  By default, Angie uses Docker's DNS
resolver (`127.0.0.11`) to look up the service name `yii-app` on the shared
network.

> [!NOTE]
> Existing applications can still use `VIRTUAL_HOST` and `VIRTUAL_PORT`. To migrate, replace them with
> `angie.virtual-host` and `angie.virtual-port` on all replicas of a service together. For a given domain,
> Angie prefers containers with the host label and ignores containers that declare it only through `VIRTUAL_HOST`.
> The port label takes precedence over `VIRTUAL_PORT` on each container.
>
> If you used the previous example, remove the `ANGIE_RESOLVER` and `ANGIE_RESOLVER_VALID` overrides from
> `angie-proxy`. Public DNS servers can't resolve Compose service names.

## Optional application labels

For example, to allow requests up to 20 MB and wait up to two minutes
between reads from the application, extend the `labels` block on `yii-app`:

```yaml
labels:
  angie.virtual-host: "example-demo.example.com"
  angie.virtual-port: "80"
  angie.client-max-body-size: "20m"
  angie.proxy-read-timeout: "120s"
```

| Label | Effect |
| --- | --- |
| `angie.upstream` | Overrides the Compose service name for DNS lookups. Use a network alias such as `yii-backend` without a port. |
| `angie.lb-method` | Selects how Angie distributes requests across replicas. For example, `least_conn` sends requests to the replica with the fewest active connections. |
| `angie.virtual-proto` | Sets the protocol Angie uses to reach the application. The default is `http`. Use `https` if the application serves TLS on the specified port. |
| `angie.ssl-redirect` | Redirects HTTP requests to HTTPS by default. Set it to `"false"` to forward HTTP requests to the application as well. |
| `angie.client-max-body-size` | Limits the request body size for HTTPS requests. The default is `1m`. |
| `angie.proxy-read-timeout` | Sets the timeout between successive reads from the application for HTTPS requests. The default is `60s`. |
| `angie.server-snippet` | Adds directives to the HTTPS `server` block, for example `client_body_timeout 30s;`. |
| `angie.location-snippet` | Adds directives to the HTTPS `location /` block, for example `proxy_buffering off;`. |

Angie inserts snippets directly into its configuration. Use only trusted
directives and include the terminating semicolon. For `angie.lb-method`,
Angie adds the semicolon for you.

## Starting the services

Start the proxy and application containers:

```bash
docker compose up -d
```

## Adding another application

Point a second domain to the same server and replace
`example-demo2.example.com` with that domain.  Add the application to
`services` in `docker-compose.yml` and attach it to the `proxy` network:

```yaml
services:
  second-app:
    image: traefik/whoami
    labels:
      angie.virtual-host: "example-demo2.example.com"
      angie.virtual-port: "80"
    networks:
      - proxy
```

Apply the changes:

```bash
docker compose up -d
```

## How it works

Angie Docker Proxy monitors the Docker API and groups application containers
by domain.  It generates the Angie configuration, obtains TLS certificates
using ACME, and forwards incoming requests to the corresponding containers
through the shared Docker network.

The proxy detects when you add, remove, or update a container. It generates
and checks the new configuration.  If the check succeeds, Angie reloads
gracefully and keeps existing connections open.

For configuration options and implementation details, see the [Angie Docker
Proxy documentation](https://hub.docker.com/r/angiesoftware/proxy).

## Verification

Check the containers:

```bash
docker compose ps
```

Check the HTTP redirect:

```bash
curl -I http://example-demo.example.com/
```

Expected result:

```text
HTTP/1.1 301 Moved Permanently
Location: https://example-demo.example.com/
```

Check HTTPS:

```bash
curl -I https://example-demo.example.com/
```

For an application that serves its home page at `/`, expect a `200` response
over HTTP/2 or HTTP/1.1.

Check the certificate:

```bash
echo | openssl s_client \
  -connect example-demo.example.com:443 \
  -servername example-demo.example.com 2>/dev/null \
  | openssl x509 -noout -issuer -subject -dates
```

Expected issuer:

```text
Let's Encrypt
```

## Logs

Proxy logs:

```bash
docker compose logs -f angie-proxy
```

If HTTPS fails after you add a domain, check Angie's error log for ACME
challenge failures and scheduled retries.

```bash
docker compose exec angie-proxy tail -n 50 /var/log/angie/error.log
```

## Stopping the services

Stop the services:

```bash
docker compose down
```

Stop the services and remove the certificates:

```bash
docker compose down -v
```

## Limitations

This setup targets Docker Compose. Kubernetes doesn't expose workloads
through the Docker API and requires an Ingress or Gateway API
controller. Docker Swarm also uses the Docker API, but Swarm deployment
isn't covered in this guide.

## For more information

- [Angie Docker Proxy
  documentation](https://hub.docker.com/r/angiesoftware/proxy)
- [Yii Application Template](https://github.com/yiisoft/app)
- [Docker in Yii Application
  Templates](https://yiisoft.github.io/docs/guide/tutorial/docker.html)
- [Docker Compose documentation](https://docs.docker.com/compose/)
