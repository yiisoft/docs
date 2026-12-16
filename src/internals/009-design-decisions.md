# 009 — Design Decisions

In this document, we list important design decisions taken during Yii3 development.

## Remove magic properties

In Yii 2, magic properties let you start with a public property.
Later, you could use magic methods to call a getter and setter without changing the calling code.

The main reason for removal in Yii 3 is that it resulted in using public
properties everywhere, thus lack of encapsulation and code fragility.

## Remove the service locator

Service locator both Yii 1 and Yii 2 was convenient but was also abused a lot.
Yii 2 offered a dependency injection container, but developers generally preferred the service locator.
Depending on the locator itself coupled components tightly and made the code hard to test.

Yii 3 relies on dependency injection only lowering coupling significantly and
making code way more testable.

## Extract general packages

Yii 1 and Yii 2 were fully closed communities. All the code we had wasn't useful
outside Yii, and most of the "external" code wasn't useful in Yii without
wrappers. Other communities often praised the design and unique features of many parts of Yii.
They wanted to use these parts as standalone packages.

For Yii 3, the team extracted components such as cache, RBAC, and view into framework-independent packages.
This has several benefits.

- Increased usage and contribution
- Yii team could delegate maintenance
- Independent releases are possible

## Adopt PSRs

The team adopted some PSRs in Yii 2, such as PSR-4 and PSR-2.
Although Yii is part of PHP-FIG, the team generally didn't adopt PSR interfaces at the time.
When Yii 2 came out, these interfaces were still in development or lacked widespread adoption.

Yii3 benefits from PSRs since there are nowadays many ready-to-use libraries
that one can get via Composer: cache backends, middleware, loggers, DI containers,
etc.

Implementing PSRs lets more projects use these general packages and encourages more contributions.

## Improve DI container

The Yii 2 container focused on Yii 2 components. Its API made configuring general PHP classes awkward.

In Yii3, we designed the container to make it easy to configure any PHP class.

That should result in the absence of Yii-specific wrapper packages and more direct
usages of Composer packages.

## Adopt strict types

We introduced strict types for the following reasons.

- PHP 7 is now mainstream
- While they solve no significant Yii 2 problems, they help to avoid many day-to-day
  development issues

## Adopt SemVer

Yii 2 has its own version policy. Problems:

- It wasn't standard
- Composer relies on SemVer
- It's hard to support a framework built on top of packages if the versioning policy
  isn't strict

## Prevent validators mutating data

In Yii 1 and Yii 2, validators such as "date" were mutating data.
It was confusing for a validation process not initially meant to mutate data it validates.

[See related discussion](https://forum.yiiframework.com/t/saving-or-killing-non-validation-in-validators/126086).
