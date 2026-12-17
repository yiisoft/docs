# 007 — Exceptions

- Throw exceptions instead of returning an error code.
- Each exception class name must end with `Exception`.
- Use grammatically correct error messages including ending punctuation,
  that's most exceptions must end with a period.
- You must use `\InvalidArgumentException` directly. You should avoid
  subclassing it.
- Never catch `\InvalidArgumentException`.

## Referencias

- [International community discussion and
  poll](https://forum.yiiframework.com/t/naming-exceptions/126613/6)
- [Russian community discussion and
  poll](https://yiiframework.ru/forum/viewtopic.php?f=39&t=51290)
