# 021 — Changelog e upgrade

Para todos os pacotes lançados, mantemos um changelog detalhado e um guia de
upgrade.

## Changelog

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

- New — Novas funcionalidades.
- Chg — Mudanças gerais.
- Enh — Melhorias em funcionalidades existentes.
- Bug — Correções de bugs.

List changes in the changelog in this order — New, Chg, Enh, Bug.

"#42" above is the number of issue or pull requests corresponding to the
change. "author1" is the GitHub nickname of the code author. "author2" is an
additional author. You MUST prefix each author's nickname with `@`.

## Upgrade

Create an upgrade guide for each new major version that breaks compatibility
with the previous version.  It describes steps necessary to upgrade
application code.

O nome do arquivo é `UPGRADE.md`. O formato é o seguinte:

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
