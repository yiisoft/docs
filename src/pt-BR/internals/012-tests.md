# 012 — Testes

We use [PHPUnit](https://phpunit.de/) to run unit tests for each package.
Follow these guidelines when designing tests.

- By default, you should mark test classes as `final`.
- Prefix test methods with `test`. Do not use the `@test` annotation.
- O nome do método de teste deve refletir o propósito do teste.
- Do not use "should" in test method names.
- Se necessário, o phpdoc do método de teste pode descrever o comportamento
  esperado.
- O teste deve seguir o AAA: primeiro prepare (arrange) as pré-condições
  necessárias, depois aja (act) e, por fim, verifique (assert) os resultados
  esperados.
- Deve haver um caso de teste por método de teste, ou seja, um único AAA.
- Tests must use the public API. Avoid accessing private properties or
  methods and making assumptions about the internals of the class you test.
- Os testes não devem depender do composer-config-plugin nem do container de
  DI, a menos que seja necessário.
