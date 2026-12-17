# Resposta

Uma resposta HTTP tem um código e uma mensagem de status, um conjunto de
headers e um corpo:

```
HTTP/1.1 200 OK
Date: Mon, 27 Jul 2009 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
Last-Modified: Wed, 22 Jul 2009 19:15:56 GMT
Content-Length: 6 
Content-Type: text/html
Connection: Closed

Hello!
```

O Yii usa o [`Response` da PSR-7](https://www.php-fig.org/psr/psr-7/) na
aplicação web para representar a resposta.

Controller actions or other middleware should construct and return the
response object.  Usually, the middleware has a response factory injected
into its constructor.

```php
use Psr\Http\Message\ResponseFactoryInterface;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;

final readonly class PostAction
{
    public function __construct(
        private ResponseFactoryInterface $responseFactory
    )
    {
    }

    public function view(ServerRequestInterface $request): ResponseInterface
    {
        $response = $this->responseFactory->createResponse();
        $response->getBody()->write('Hello!');
        return $response;
    }
}
```

## Código de status

Você pode definir o código de status assim:

```php
use Yiisoft\Http\Status;

$response = $response->withStatus(Status::NOT_FOUND);
```

A maioria dos códigos de status está disponível na classe `Status`, por
conveniência e legibilidade.

O router pode retornar uma resposta antes de a action rodar.  Por exemplo,
uma requisição `OPTIONS` para o caminho de uma rota conhecida recebe
automaticamente uma resposta `204 No Content` com um header `Allow` listando
os métodos suportados.  Veja [Respostas OPTIONS
automáticas](routing.md#respostas-options-automaticas) para os detalhes de
roteamento.

## Headers

Você pode definir headers assim:

```php
$response = $response->withHeader('Content-type', 'application/json');
```

Se for preciso acrescentar um valor a um header existente:

```php
$response = $response->withAddedHeader('Set-Cookie', 'qwerty=219ffwef9w0f; Domain=somecompany.co.uk; Path=/; Expires=Wed, 30 Aug 2019 00:00:00 GMT');
```

You can also remove headers if needed.

```php
$response = $response->withoutHeader('Set-Cookie');
```

## Corpo

O corpo da resposta é um objeto que implementa
`Psr\Http\Message\StreamInterface`.

Você pode escrever nele pela própria interface:

```php
$body = $response->getBody();
$body->write('Hello');
```


## Exemplos

### Redirecionando

```php
use Yiisoft\Http\Status;

return $response
  ->withStatus(Status::PERMANENT_REDIRECT)
  ->withHeader('Location', 'https://www.example.com');  
```

Existem status diferentes usados para redirecionamento:

| Code | Usage                        | What is it for                                                                                                                                                          |
|------|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 301  | `Status::MOVED_PERMANENTLY`  | Permanently changed a URL structure. Search engines update their indexes, and browsers cache it.                                                                        |
| 308  | `Status::PERMANENT_REDIRECT` | Like 301, but guarantees the HTTP method won't change.                                                                                                                  |
| 302  | `Status::FOUND`              | Temporary changes like maintenance pages. Future requests should use the original URL. Search engines typically don't update their indexes.                           |
| 307  | `Status::TEMPORARY_REDIRECT` | Like 302, but guarantees the HTTP method won't change.                                                                                                                  |
| 303  | `Status::SEE_OTHER`          | After form submissions to prevent duplicate submissions if the user refreshes. Explicitly tells to use `GET` for the redirect, even if the original request was `POST`. |

### Respondendo com JSON

```php
use Yiisoft\Http\Status;
use Yiisoft\Json\Json;

$data = [
    'account' => 'samdark',
    'value' => 42
];

$response->getBody()->write(Json::encode($data));
return $response
    ->withStatus(Status::OK)
    ->withHeader('Content-Type', 'application/json');
``` 
