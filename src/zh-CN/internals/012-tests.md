# 012 — 测试

We use [PHPUnit](https://phpunit.de/) to run unit tests for each package.
Follow these guidelines when designing tests.

- By default, you should mark test classes as `final`.
- Prefix test methods with `test`. Do not use the `@test` annotation.
- 测试方法名称必须反映测试的目的。
- Do not use "should" in test method names.
- 如有必要，测试方法的 phpdoc 可以描述期望的行为。
- 测试必须遵循 AAA 模式：首先安排（Arrange）必要的前置条件，然后执行（Act），最后断言（Assert）预期结果。
- 每个测试方法必须只有一个测试用例，即单个 AAA。
- Tests must use the public API. Avoid accessing private properties or
  methods and making assumptions about the internals of the class you test.
- 除非必要，测试不应依赖 composer-config-plugin 和 DI 容器。
