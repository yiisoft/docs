# 025 — Translation

To translate a page, edit its `.po` file in `_translations/po/<language>/`.
[po4a](https://github.com/mquinson/po4a) combines the English Markdown with your translations to generate
the pages in `src/<language>/`. The next run overwrites any changes you make directly to those pages.

## Find the translation file

Start with the English file path. Remove `src/`, replace each remaining `/` with `_`, and append `.po`.
For example, to translate the [Aliases](../guide/concept/aliases.md) page into Russian, use the following files.

| Purpose | Path |
| --- | --- |
| English source | `src/guide/concept/aliases.md` |
| File to edit | `_translations/po/ru/guide_concept_aliases.md.po` |
| Generated page | `src/ru/guide/concept/aliases.md` |

The same rule applies to the cookbook, internals, and the home page (`src/index.md`).
If your language has no directory in `_translations/po/`, [open an issue](https://github.com/yiisoft/docs/issues/new)
to request it.

## Translate a page

1. Open the `.po` file in a translation editor such as [Poedit](https://poedit.net/).
2. For each English string (`msgid`), enter the translation in `msgstr`. Leave `msgid` unchanged.
   If a translation is marked as fuzzy, review it against the current English text and clear the flag when it's accurate.
3. Preserve Markdown formatting, link destinations, and code. In [alert blocks](014-docs.md#blocks),
   keep markers such as `[!NOTE]` and translate the message.
4. Save the `.po` file, commit it, and open a pull request against `yiisoft/docs`.

The [Update translations workflow](https://github.com/yiisoft/docs/actions/workflows/translate.yml)
runs on pull requests that change files in `_translations/`. It also runs when changes to `src/` or
`_translations/` reach `master`.

## Translate changes to the English source

If your pull request changes only English Markdown, the workflow updates the `.po` files after the merge.
Wait for the workflow to finish, pull the latest `master`, and submit the translations in a separate pull request.

To include both changes in one pull request, run `make po4a` from the repository root after editing the English source.
This requires Docker and Make. Edit the updated `.po` files and run `make po4a` again to regenerate the translated pages.
