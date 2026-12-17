# 026 — Deprecation policy

A deprecated API still works, but the package may remove it in a future
major release. Check the PHPDoc and the package's `CHANGELOG.md` for
migration instructions. You can usually migrate within the same major
version.  Before upgrading to a new major version, check the package's
`UPGRADE.md` for removals and other breaking changes.

## When to deprecate

This policy covers the public API of each [stable
package](000-packages.md#versions), including documented configuration
options and behavior. It excludes code marked `@internal`.

Introduce deprecations in a minor or major release. Keep the deprecated API
working for the rest of that major version. For example, an API deprecated
in `2.3.0` must keep working in all later `2.x` releases. You can remove it
in `3.0.0` or a later major release. You don't need to wait for another
minor release.

Whenever practical, deprecate an API before removing it and offer a
replacement in the same release or earlier.  If advance deprecation is
impractical, you can make a breaking change directly in a major release. For
example, the old and new behaviors may be incompatible. Explain how to
migrate in the [upgrade guide](021-changelog-upgrade.md#upgrade).

## How to deprecate

1. Add `@deprecated` to the declaration's PHPDoc. Explain what to use
   instead or how to stop using the feature.
2. Add a `Chg` entry with migration steps to the
   [changelog](021-changelog-upgrade.md#changelog). Include the version in
   PHPDoc if you know it.
3. Update affected examples to use the replacement. Keep tests for the old
   behavior while the package supports it.

For example, in `yiisoft/db-migration`, replacing
`MigrationBuilder::batchInsert()` also changes the argument order.  Mention
this in the deprecation message.

```php
/**
 * @deprecated Use {@see MigrationBuilder::insertBatch()} with `$rows` before `$columns`.
 */
```

If you deprecate only a parameter, an option, or a specific value, document
the change next to that item.  Leave the method itself unmarked. For
example, `yiisoft/hydrator` deprecates only the `..` range syntax in the
`characters` parameter of `Trim`. Users can replace `'0..9'` with
`'0123456789'`.

Use PHPDoc by default. If static analysis can't identify a deprecated use,
you may trigger `E_USER_DEPRECATED` only for that use. Name the deprecated
usage and explain how to migrate.

## How to remove a deprecated API

When you remove the API, list the removal in `CHANGELOG.md` and give
migration instructions in `UPGRADE.md`.  For a change in argument order,
show both calls.

```php
// Before
$builder->batchInsert($table, $columns, $rows);

// After
$builder->insertBatch($table, $rows, $columns);
```
