# 012 — Tests

We use [PHPUnit](https://phpunit.de/) to run unit tests for each package.
Follow these guidelines when designing tests.

- By default, you should mark test classes as `final`.
- Prefix test methods with `test`. Do not use the `@test` annotation.
- The test method name must reflect the purpose of the test.
- Do not use "should" in test method names.
- If necessary, the test method phpdoc may describe the desired behavior.
- The test must follow AAA: first arrange the necessary preconditions, then
  act, then assert expected results.
- There must be one test case per test method that's a single AAA.
- Tests must use the public API. Avoid accessing private properties or
  methods and making assumptions about the internals of the class you test.
- Tests shouldn't rely on composer-config-plugin and DI container unless
  necessary.
