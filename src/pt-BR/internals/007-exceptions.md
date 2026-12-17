# 007 — Exceções

- Lance exceções em vez de retornar um código de erro.
- Each exception class name must end with `Exception`.
- Use mensagens de erro gramaticalmente corretas, incluindo a pontuação
  final, ou seja, a maioria das exceções deve terminar com ponto.
- You must use `\InvalidArgumentException` directly. You should avoid
  subclassing it.
- Never catch `\InvalidArgumentException`.

## Referências

- [Discussão e enquete na comunidade
  internacional](https://forum.yiiframework.com/t/naming-exceptions/126613/6)
- [Discussão e enquete na comunidade
  russa](https://yiiframework.ru/forum/viewtopic.php?f=39&t=51290)
