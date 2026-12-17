# 什么是 Yii

Yii 是一个高性能、基于包的 PHP 框架，用于开发现代应用程序。Yii（发音为 `Yee` 或
`[ji:]`）在中文中意为“简单且不断演进”。你也可以把它看作是 **Yes It Is**（是的，就是它）的首字母缩写！

## Yii 最擅长什么

Yii 是一个通用的 Web 编程框架。你可以使用它来开发各种类型的 PHP Web
应用程序。由于其架构和完善的缓存支持，它特别适合开发大型应用程序，如门户网站、内容管理系统、电子商务、REST API 等。

## Yii 与其他框架相比如何？

如果您已经熟悉其他框架，您可能会想了解 Yii 与它们的比较：

- Yii 秉持 [务实和有益的理念](../../internals/001-yii-values.md)，致力于实现：
  - 开发和执行两方面的高性能。
  - 方便可定制的默认配置。
  - 实践导向。
  - 简洁性。
  - 明确性。
  - 一致性。
  
  Yii will never try to over-design things mainly to follow some design patterns.
- Yii extensively uses PSR interfaces with the ability to reuse what PHP community created and even
  replace core implementations if needed.
- Yii is both a set of libraries and a full-stack framework. Its proven, ready-to-use features
  include caching, logging, template engine, data abstraction, development tools, code generation, and more.
- Yii is extensible. You can customize or replace every piece of the core's code. You can also
  take advantage of Yii's solid architecture to use or develop redistributable packages.
- High performance is always a primary goal of Yii.

A [strong core developer team](https://www.yiiframework.com/team/) supports
Yii with funding from the [OpenCollective
foundation](https://opencollective.com/yiisoft). A large community of
professionals also contributes to Yii's ongoing development. The team
follows web development trends and studies the best practices and features
of other frameworks and projects. It incorporates the most relevant ones
into the core framework and makes them available through simple, elegant
interfaces.


## Yii 版本

Yii 目前有三个主要版本：1.1、2.0 和 3.0。

- 1.1 版本是旧一代，目前处于功能冻结的错误修复模式。
- 2.0 版本是当前稳定版本，处于功能冻结的错误修复模式。
- 3.0 版本是目前正在开发的版本。本指南主要介绍第 3 个版本。


## 要求和先决条件

Yii3 需要 PHP 8.2 或更高版本，但某些包也可以与较旧的 PHP 一起使用，例如 PHP 7.4。

使用 Yii 需要具备面向对象编程（OOP）的基础知识，因为 Yii 是一个纯 OOP 框架。Yii3 还利用了最新的 PHP
特性，例如类型声明和生成器。理解这些概念将帮助您更快地上手 Yii3。

