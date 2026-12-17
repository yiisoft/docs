# 021 — 变更日志和升级

对于所有已发布的包，我们都有详细的变更日志和升级指南。

## 变更日志

Write a changelog entry for each release in `CHANGELOG.md`. Use the
following format.

```markdown
# My package Change Log

## 1.0.2 under development

- no changes in this release.

## 1.0.1 March 23, 2021

- Bug #42: Short description of the change (@author1, @author2)

## 1.0.0 February 02, 2021

- Initial release.
```

In this example, `My package` is the package name. The release date follows
the version number `1.0.1`.  For each version, there are a number of lines
listing the changes.  "Bug" refers to a change type.  Use the following
change types.

- New — 新功能。
- Chg — 一般变更。
- Enh — 现有功能增强。
- Bug — Bug 修复。

List changes in the changelog in this order — New, Chg, Enh, Bug.

"#42" above is the number of issue or pull requests corresponding to the
change. "author1" is the GitHub nickname of the code author. "author2" is an
additional author. You MUST prefix each author's nickname with `@`.

## 升级

Create an upgrade guide for each new major version that breaks compatibility
with the previous version.  It describes steps necessary to upgrade
application code.

文件名为 `UPGRADE.md`。格式如下：

```markdown
# Upgrading Instructions for my package

This file contains the upgrade notes. These notes highlight changes that could break your
application when you upgrade the package from one version to another.

> **Important!** The following upgrading instructions are cumulative. That is, if you want
> to upgrade from version A to version C and there is version B between A and C, you need
> to follow the instructions for both A and B.

## Upgrade from 2.x

- Public method `test()` was removed. Use `perform()` instead.

## Upgrade from 1.x

- Clean up the cache after upgrading. Old cache is not compatible with new code.
```
