# 007 — Exceptions

- Throw exceptions instead of returning an error code.
- End each exception class name with `Exception`.
- Use grammatically correct error messages including ending punctuation, that's most exceptions must end with a period.
- Use `\InvalidArgumentException` directly. Do not subclass it.
- Never catch `\InvalidArgumentException`.

## References

- [International community discussion and poll](https://forum.yiiframework.com/t/naming-exceptions/126613/6)
- [Russian community discussion and poll](https://yiiframework.ru/forum/viewtopic.php?f=39&t=51290)
