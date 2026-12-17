# 009 — 设计决策

在本文档中，我们列出了 Yii3 开发过程中做出的重要设计决策。

## 移除魔术属性

In Yii2, magic properties let you start with a public property.  Later, you
could use magic methods to call a getter and setter without changing the
calling code.

The main reason for removal in Yii3 is that it resulted in using public
properties everywhere, thus lack of encapsulation and code fragility.

## 移除服务定位器

Service locator both Yii 1 and Yii2 was convenient but was also abused a
lot.  Yii2 offered a dependency injection container, but developers
generally preferred the service locator.  Depending on the locator itself
coupled components tightly and made the code hard to test.

Yii3 relies on dependency injection only lowering coupling significantly and
making code way more testable.

## 提取通用包

Yii 1 and Yii2 were fully closed communities. All the code we had wasn't
useful outside Yii, and most of the "external" code wasn't useful in Yii
without wrappers. Other communities often praised the design and unique
features of many parts of Yii.  They wanted to use these parts as standalone
packages.

For Yii3, the team extracted components such as cache, RBAC, and view into
framework-independent packages.  This has several benefits.

- 增加使用和贡献
- Yii 团队可以委托维护
- 可以独立发布

## 采用 PSR

The team adopted some PSRs in Yii2, such as PSR-4 and PSR-2.  Although Yii
is part of PHP-FIG, the team generally didn't adopt PSR interfaces at the
time.  When Yii2 came out, these interfaces were still in development or
lacked widespread adoption.

Yii3 从 PSR 中受益，因为现在有许多可以通过 Composer 获得的即用型库：缓存后端、中间件、日志记录器、DI 容器等。

Implementing PSRs lets more projects use these general packages and
encourages more contributions.

## 改进 DI 容器

The Yii2 container focused on Yii2 components. Its API made configuring
general PHP classes awkward.

In Yii3, we designed the container to make it easy to configure any PHP
class.

这应该会导致不再需要 Yii 特定的包装器包，并更直接地使用 Composer 包。

## 采用严格类型

We introduced strict types for the following reasons.

- PHP 7 现在已成为主流
- While they solve no significant Yii2 problems, they help to avoid many
  day-to-day development issues

## 采用 SemVer

Yii2 has its own version policy. Problems:

- 它不是标准的
- Composer 依赖于 SemVer
- 如果版本策略不严格，很难支持建立在包之上的框架

## 防止验证器改变数据

In Yii 1 and Yii2, validators such as "date" were mutating data.  It was
confusing for a validation process not initially meant to mutate data it
validates.

[查看相关讨论](https://forum.yiiframework.com/t/saving-or-killing-non-validation-in-validators/126086)。
