# 017 - Tags

Template authors use tags repeatedly in views. Keep tag syntax concise and
easy to read and write.

## Nomes de classes

- As tags não têm prefixo nem sufixo, a menos que sejam uma classe base
  abstrata.
- Se a tag representa uma especificação, use o nome usado na especificação.

## Herança

You can use inheritance with the following restrictions.

- Se uma classe não é abstrata, ela deve ser final.
- Keep the hierarchy as linear as possible.

## Imutabilidade

As tags devem:

- Não ter estado.
- Ser imutáveis. Todo método que modifica uma configuração retorna um clone
  com a configuração alterada.
- Não ter efeitos colaterais. Várias chamadas do mesmo método com o mesmo
  argumento devem dar o mesmo resultado.

## Métodos

### Nomes

- Diferente de outras classes, os métodos que retornam um clone do objeto
  com algumas propriedades modificadas não têm prefixo.
- Mantenha os nomes dos métodos o mais curtos possível, sem prejudicar a
  legibilidade.
- Se a tag representa uma especificação, use o nome usado na especificação.

### Flags booleanas

Name the method after the boolean attribute and give it a boolean flag
argument.
