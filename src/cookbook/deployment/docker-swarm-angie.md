# Deploying Yii applications to Docker Swarm with Angie

On a single-node Swarm, [Angie](https://en.angie.software/angie/docs/installation/docker/) can route HTTPS requests
directly to your Yii containers. Its Docker module watches container labels and updates the upstream group as
Swarm starts and stops replicas. Its ACME client obtains and renews a certificate from Let’s Encrypt.

This setup assumes all replicas run on the same host. The Docker API on that host only lists local containers.
For a project running under Docker Compose, see [Angie Docker Proxy](angie-docker-proxy.md).

## Prepare the server

You'll need a Linux server with Docker Engine, a domain pointing to the server, and a Yii application image
that serves HTTP on port 80. Make sure ports 80 and 443 are free and open to incoming TCP connections.
Angie uses port 80 for the HTTP-01 challenge and port 443 for HTTPS.

If the server isn't already part of a Swarm, initialize one:

```bash
docker swarm init
```

## Configure Angie

Save the following as `angie.conf`. Replace every occurrence of `app.example.com` with your domain and
`admin@example.com` with your email address.

```nginx
user angie;
worker_processes 2;
error_log /dev/stderr notice;

events {}

http {
    access_log /dev/stdout;
    resolver 127.0.0.11 ipv6=off;
    docker_endpoint http://socket:2375;

    upstream yii {
        zone yii 64k;
    }

    acme_client letsencrypt https://acme-v02.api.letsencrypt.org/directory
                email=admin@example.com;

    server {
        listen 80;
        server_name app.example.com;
        location / {
            return 301 https://app.example.com$request_uri;
        }
    }

    server {
        listen 443 ssl;
        server_name app.example.com;

        acme letsencrypt;
        ssl_certificate $acme_cert_letsencrypt;
        ssl_certificate_key $acme_cert_key_letsencrypt;

        location / {
            proxy_set_header Host $server_name;
            proxy_set_header Forwarded "";
            proxy_set_header X-Forwarded-Host $server_name;
            proxy_set_header X-Forwarded-Port $server_port;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Forwarded-For $remote_addr;
            proxy_pass http://yii;
        }
    }
}
```

The [Docker module](https://en.angie.software/angie/docs/configuration/modules/http/http_docker/) uses the shared
memory zone in `upstream yii` to share the list of container addresses across workers. The group starts empty.
Docker's embedded DNS server at `127.0.0.11` resolves names for Angie.

The `acme letsencrypt` directive in the HTTPS server tells Angie which domain to include in the certificate.
Angie's built-in [HTTP-01 handler](https://en.angie.software/angie/docs/configuration/acme/) answers challenges
on port 80 before the redirect in `location /` runs. The suffix in both
[certificate variables](https://en.angie.software/angie/docs/configuration/modules/http/http_acme/)
matches the client name, `letsencrypt`.

## Configure Yii to trust Angie

Yii sees an HTTP connection from Angie. To recover the original client IP and HTTPS scheme, install
[`yiisoft/proxy-middleware`](https://github.com/yiisoft/proxy-middleware) and add
`Yiisoft\ProxyMiddleware\TrustedHostsNetworkResolver` to your [middleware stack](../../guide/structure/middleware.md).
Use `withTrustedIps()` to trust only Angie's IP address on the `web` network. Update it if Swarm assigns a new
address when replacing the Angie task.

Angie overwrites `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` and `X-Forwarded-Port` and removes
the `Forwarded` header so clients can't supply their own values. See the
[trusted request guide](../../guide/security/trusted-request.md) for background.

## Define the stack

Save the following as `stack.yml` alongside `angie.conf`. Replace `registry.example.com/team/app:1.0` with your
image. If the application listens on a different HTTP port, change the label value to match.

```yaml
version: "3.8"
services:
  angie:
    image: docker.angie.software/angie:1.12.6-minimal
    command:
      - /bin/sh
      - -ec
      - |
        echo "Waiting for the Docker socket proxy"
        timeout 30 sh -c '
          until wget -q -T 2 -O /dev/null http://socket:2375/_ping; do sleep 1; done
        ' || {
          echo "Docker socket proxy unavailable after 30 seconds" >&2
          exit 1
        }
        exec angie -g "daemon off;"
    ports:
      - target: 80
        published: 80
        mode: host
      - target: 443
        published: 443
        mode: host
    configs:
      - source: angie_v1
        target: /etc/angie/angie.conf
    volumes:
      - certificates:/var/lib/angie/acme
    networks: [web, discovery]

  socket:
    image: tecnativa/docker-socket-proxy:3.4
    environment:
      CONTAINERS: "1"
      EVENTS: "1"
      POST: "0"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks: [discovery]

  app:
    image: registry.example.com/team/app:1.0
    networks: [web]
    labels:
      angie.http.upstreams.yii.port: "80"
    deploy:
      endpoint_mode: dnsrr

configs:
  angie_v1:
    file: ./angie.conf

volumes:
  certificates:

networks:
  web: {}
  discovery:
    internal: true
```

Put the label under `services.app.labels`. Swarm copies it to each task container.
[Deploy labels](https://docs.docker.com/reference/compose-file/deploy/#labels) apply only to the service,
so Angie can't discover containers through them. The `yii` in the label matches the upstream name in `angie.conf`.

Only Angie publishes ports. The application shares the `web` network with Angie. A separate internal network
connects Angie to the [Docker socket proxy](https://github.com/Tecnativa/docker-socket-proxy).
Angie uses `CONTAINERS` to discover running containers and `EVENTS` to track changes as replicas start and stop.

Swarm starts services independently. If the socket proxy doesn't respond within 30 seconds, the Angie task
logs an error and exits so Swarm can restart it. Check `docker service logs yii_socket` if this keeps happening.

> [!WARNING]
> Keep the socket proxy private. The container API can expose sensitive information about other containers
> on the host. A read-only socket mount alone doesn't restrict API operations. The proxy filters requests
> and blocks writes.

## Deploy and verify

Run these commands from the directory containing both files. For a private registry, sign in with
`docker login registry.example.com` first.

```bash
docker stack deploy --with-registry-auth -c stack.yml yii
docker stack services yii
docker service logs yii_angie
```

Wait for all three services to show `1/1`. Look for a `Docker peer` entry for the `yii` upstream and a certificate
issuance message. The first HTTPS connection may fail while Angie obtains the certificate.
The `certificates` volume preserves the account and keys across Angie restarts.

```bash
curl -I 'http://app.example.com/hello?name=Yii'
curl -fsS https://app.example.com/
```

The first request should return a `301` redirect to `https://app.example.com/hello?name=Yii`.
The second should return your application's home page with a trusted certificate.

If your app supports multiple replicas, check discovery without restarting Angie:

```bash
docker service scale yii_app=2
docker service logs --tail 20 yii_angie
docker service scale yii_app=1
```

Look for a second peer address in the log. If you get a `502 Bad Gateway`, check the label placement, upstream
name, and HTTP port. Use `docker service ps yii_app --no-trunc` to check whether the application started.

To change `angie.conf`, increment both occurrences of `angie_v1` in `stack.yml` to `angie_v2` and deploy again.
Swarm configs are immutable. Expect a short interruption while Swarm replaces the single Angie task.
