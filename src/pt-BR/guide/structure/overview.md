# Visão geral

O código de aplicações Yii normalmente é agrupado em módulos por
contexto. Dentro de cada módulo, pode haver um agrupamento por tipo.

Por exemplo, se a aplicação for uma loja online, os contextos poderiam ser:

- Cliente
  - Perfil
  - Lista de produtos
  - Checkout
- Logística
- Entrega
  - Endereços
- Helpdesk
  - Suporte
  - Reclamações
  - Devoluções
- Contabilidade
  - Devoluções
  - Transações
  - Impostos

Para um contexto "Customer", localizado no namespace `App\Customer`, a
estrutura seria:

```
App/
  Customer/                          <-- namespace do módulo
    Entity/
      Customer.php                   <-- entidade compartilhada por "Profile" e "Checkout"
    Profile/
      Widget/
        Gravatar.php
      ProfileRepository.php          <-- o repositório geralmente é específico do contexto
      ProfileController.php          <-- ponto de entrada de "Customer\Profile"
    ProductList/                     <-- namespace do módulo 
      Entity/                        <-- entidades específicas de "Customer\ProductList"
        Category.php
        Product.php
      ProductsListController.php     <-- ponto de entrada de "Customer\ProductList"
    Checkout/                        <-- namespace do módulo
      CheckoutController.php
```

A context may include sub-contexts. If several contexts share a class, move
it to their common ancestor.

A context may have [an entry point called an action or a
controller](action.md). Its job is to take [a request
instance](../runtime/request.md), pass it to [domain
layer](../../cookbook/organizing-code/domain.md) in a suitable format, and
create [a response](../runtime/response.md) based on domain layer return.

Além disso, aplicações Yii também têm o seguinte:

* [scripts de entrada](entry-script.md): são scripts PHP acessíveis
  diretamente pelos usuários finais.  Eles são responsáveis por iniciar um
  ciclo de tratamento de requisição. Normalmente, um único script de entrada
  atende a aplicação inteira.
* [serviços](../../cookbook/organizing-code/service.md): normalmente são
  objetos sem estado registrados no container de dependências que fornecem
  diversos métodos de ação.
* [middleware](middleware.md) runs code before and after action handlers
  process each request.
