# Fazendo deploy de aplicações Yii com o Angie Docker Proxy

[Angie Docker Proxy](https://hub.docker.com/r/angiesoftware/proxy) is a
small reverse proxy for Docker Compose projects.  It runs in a separate
container alongside your applications and reads the Docker API through the
Docker socket.  It reads Docker labels on each application container to
match public domains to internal ports.  It generates the Angie
configuration and automatically obtains TLS certificates using ACME.

Essa abordagem é útil quando você precisa rodar várias aplicações web em um
servidor e habilitar HTTPS para elas sem editar manualmente a configuração
do proxy reverso para cada domínio.

Neste exemplo, vamos conectar uma aplicação Yii em container ao Angie Docker
Proxy e configurar HTTPS automático.

Este guia assume que sua aplicação Yii já está empacotada como imagem Docker
e aceita requisições HTTP na porta 80. Construir e configurar a imagem da
aplicação está fora do escopo deste guia.

```mermaid
graph LR
    A[Internet] --> B[Proxy reverso: Angie]
    B --> C[Aplicação Yii]
    B --> D[Outra aplicação]

    subgraph Docker Compose Project
        B
        C
        D
    end
```

## Pré-requisitos

- Um servidor com uma distribuição Linux recém-instalada.
- Um nome de domínio apontando para o IP do seu servidor.
- Docker e Docker Compose.
- Portas TCP `80` e `443` abertas.
- Acesso SSH ao seu servidor.
- Conhecimento básico de Docker e de ferramentas de linha de comando.

## Estrutura do projeto

O exemplo precisa de uma única configuração do Docker Compose:

```text
yii-angie-demo/
└── docker-compose.yml
```

## Configurando o Docker Compose

Crie o `docker-compose.yml` com a configuração a seguir. Substitua:

- `admin@example.com` pelo seu endereço de e-mail;
- `registry.example.com/yii-app:1.0.0` pela imagem da sua aplicação;
- `example-demo.example.com` pelo domínio que aponta para o seu servidor.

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

## Subindo os serviços

Suba os containers do proxy e da aplicação:

```bash
docker compose up -d
```

## Adicionando outra aplicação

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

Aplique as alterações:

```bash
docker compose up -d
```

## Como funciona

Angie Docker Proxy monitors the Docker API and groups application containers
by domain.  It generates the Angie configuration, obtains TLS certificates
using ACME, and forwards incoming requests to the corresponding containers
through the shared Docker network.

The proxy detects when you add, remove, or update a container. It generates
and checks the new configuration.  If the check succeeds, Angie reloads
gracefully and keeps existing connections open.

Para opções de configuração e detalhes de implementação, veja a
[documentação do Angie Docker
Proxy](https://hub.docker.com/r/angiesoftware/proxy).

## Verificação

Verifique os containers:

```bash
docker compose ps
```

Verifique o redirecionamento HTTP:

```bash
curl -I http://example-demo.example.com/
```

Resultado esperado:

```text
HTTP/1.1 301 Moved Permanently
Location: https://example-demo.example.com/
```

Verifique o HTTPS:

```bash
curl -I https://example-demo.example.com/
```

For an application that serves its home page at `/`, expect a `200` response
over HTTP/2 or HTTP/1.1.

Verifique o certificado:

```bash
echo | openssl s_client \
  -connect example-demo.example.com:443 \
  -servername example-demo.example.com 2>/dev/null \
  | openssl x509 -noout -issuer -subject -dates
```

Emissor esperado:

```text
Let's Encrypt
```

## Logs

Logs do proxy:

```bash
docker compose logs -f angie-proxy
```

If HTTPS fails after you add a domain, check Angie's error log for ACME
challenge failures and scheduled retries.

```bash
docker compose exec angie-proxy tail -n 50 /var/log/angie/error.log
```

## Parando os serviços

Pare os serviços:

```bash
docker compose down
```

Pare os serviços e remova os certificados:

```bash
docker compose down -v
```

## Limitações

This setup targets Docker Compose. Kubernetes doesn't expose workloads
through the Docker API and requires an Ingress or Gateway API
controller. Docker Swarm also uses the Docker API, but Swarm deployment
isn't covered in this guide.

## Para mais informações

- [Documentação do Angie Docker
  Proxy](https://hub.docker.com/r/angiesoftware/proxy)
- [Template de aplicação do Yii](https://github.com/yiisoft/app)
- [Docker nos templates de aplicação do
  Yii](https://yiisoft.github.io/docs/guide/tutorial/docker.html)
- [Documentação do Docker Compose](https://docs.docker.com/compose/)
