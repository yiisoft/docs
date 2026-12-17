# Fazendo deploy de aplicações Yii com o Angie Docker Proxy

[Angie Docker Proxy](https://hub.docker.com/r/angiesoftware/proxy) is a
small reverse proxy for Docker Compose projects.  It runs in a separate
container alongside your applications and reads the Docker API through the
Docker socket.  It discovers containers using the `VIRTUAL_HOST` and
`VIRTUAL_PORT` environment variables.  It generates the Angie configuration
and automatically obtains TLS certificates using ACME.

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
    image: angiesoftware/proxy:latest
    environment:
      - ANGIE_ACME_EMAIL=admin@example.com
      - ANGIE_ACME_URL=https://acme-v02.api.letsencrypt.org/directory
      - ANGIE_RESOLVER=1.1.1.1 8.8.8.8
      - ANGIE_RESOLVER_VALID=300s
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
    environment:
      - VIRTUAL_HOST=example-demo.example.com
      - VIRTUAL_PORT=80
    networks:
      - proxy

networks:
  proxy:
    name: proxy

volumes:
  angie_acme:
```

`VIRTUAL_HOST` é o domínio público da aplicação.

`VIRTUAL_PORT` é a porta interna do container para a qual o Angie deve
encaminhar as requisições.

O Angie Docker Proxy descobre `VIRTUAL_HOST` e `VIRTUAL_PORT`
automaticamente pelas variáveis de ambiente e emite certificados usando o
módulo ACME do Angie e o Let's Encrypt.

## Subindo os serviços

Suba os containers do proxy e da aplicação:

```bash
docker compose up -d
```

## Adicionando outra aplicação

Para expor outra aplicação, adicione-a em `services` no `docker-compose.yml`
e conecte-a à rede `proxy`:

```yaml
services:
  second-app:
    image: traefik/whoami
    environment:
      - VIRTUAL_HOST=example-demo2.example.com
      - VIRTUAL_PORT=80
    networks:
      - proxy
```

Aplique as alterações:

```bash
docker compose up -d
```

## Como funciona

O Angie Docker Proxy monitora a API do Docker e descobre os containers
configurados com `VIRTUAL_HOST` e `VIRTUAL_PORT`.  Ele gera a configuração
do Angie, obtém certificados TLS via ACME e encaminha as requisições
recebidas para os containers correspondentes pela rede Docker compartilhada.

The proxy detects when you add, remove, or update a container. It
regenerates its configuration and performs a graceful reload, so it
continues to handle existing connections while it applies the changes.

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

Resultado esperado:

```text
HTTP/1.1 200 OK
Server: Angie/...
```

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
