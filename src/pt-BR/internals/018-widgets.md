# 018 - Widgets

Template authors use widgets repeatedly in views. Keep widget syntax concise
and easy to read and write.

## Nomes de classes

Os widgets não têm prefixo nem sufixo.

## Herança

You can use inheritance with the following restrictions.

- Se uma classe não é abstrata, ela deve ser final.
- Keep the hierarchy as linear as possible.

## Imutabilidade

Os widgets devem:

- Não ter estado.
- Ser imutáveis.

## Métodos

### Nomes

- Diferente de outras classes, os métodos que retornam um clone do objeto
  com algumas propriedades modificadas não têm prefixo.
- Mantenha os nomes dos métodos o mais curtos possível, sem prejudicar a
  legibilidade.

### Flags booleanas

Name the method after the boolean attribute and give it a boolean flag
argument.
