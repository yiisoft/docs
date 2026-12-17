# 009 — Decisões de design

Neste documento, listamos decisões de design importantes tomadas durante o
desenvolvimento do Yii3.

## Remover propriedades mágicas

In Yii2, magic properties let you start with a public property.  Later, you
could use magic methods to call a getter and setter without changing the
calling code.

The main reason for removal in Yii3 is that it resulted in using public
properties everywhere, thus lack of encapsulation and code fragility.

## Remover o service locator

Service locator both Yii 1 and Yii2 was convenient but was also abused a
lot.  Yii2 offered a dependency injection container, but developers
generally preferred the service locator.  Depending on the locator itself
coupled components tightly and made the code hard to test.

Yii3 relies on dependency injection only lowering coupling significantly and
making code way more testable.

## Extrair pacotes de uso geral

Yii 1 and Yii2 were fully closed communities. All the code we had wasn't
useful outside Yii, and most of the "external" code wasn't useful in Yii
without wrappers. Other communities often praised the design and unique
features of many parts of Yii.  They wanted to use these parts as standalone
packages.

For Yii3, the team extracted components such as cache, RBAC, and view into
framework-independent packages.  This has several benefits.

- Mais uso e mais contribuições
- O time do Yii pode delegar a manutenção
- Releases independentes passam a ser possíveis

## Adotar PSRs

The team adopted some PSRs in Yii2, such as PSR-4 and PSR-2.  Although Yii
is part of PHP-FIG, the team generally didn't adopt PSR interfaces at the
time.  When Yii2 came out, these interfaces were still in development or
lacked widespread adoption.

O Yii3 se beneficia das PSRs, já que hoje existem muitas bibliotecas prontas
para uso que você instala via Composer: backends de cache, middlewares,
loggers, containers de DI etc.

Implementing PSRs lets more projects use these general packages and
encourages more contributions.

## Melhorar o container de DI

The Yii2 container focused on Yii2 components. Its API made configuring
general PHP classes awkward.

In Yii3, we designed the container to make it easy to configure any PHP
class.

Isso deve resultar na ausência de pacotes wrapper específicos do Yii e em
mais uso direto de pacotes do Composer.

## Adotar strict types

We introduced strict types for the following reasons.

- O PHP 7 agora é o padrão do mercado
- While they solve no significant Yii2 problems, they help to avoid many
  day-to-day development issues

## Adotar SemVer

Yii2 has its own version policy. Problems:

- Não era um padrão
- O Composer se baseia em SemVer
- É difícil manter um framework construído sobre pacotes se a política de
  versionamento não for rígida

## Impedir que validadores alterem dados

In Yii 1 and Yii2, validators such as "date" were mutating data.  It was
confusing for a validation process not initially meant to mutate data it
validates.

[Veja a discussão
relacionada](https://forum.yiiframework.com/t/saving-or-killing-non-validation-in-validators/126086).
