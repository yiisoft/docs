# 025 — Translation

To translate a page, edit its `.po` file in `_translations/po/<language>/`.
The [po4a](https://github.com/mquinson/po4a) tool combines the English Markdown with your translations to generate
the pages in `src/<language>/`. The next run overwrites any changes you make directly to those pages.

## Find the translation file

Start with the English file path. Remove `src/`, replace each remaining `/`
with `_`, and append `.po`.  For example, to translate the
[Aliases](../guide/concept/aliases.md) page into Russian, use the following
files.

| Purpose | Path |
| --- | --- |
| English source | `src/guide/concept/aliases.md` |
| File to edit | `_translations/po/ru/guide_concept_aliases.md.po` |
| Generated page | `src/ru/guide/concept/aliases.md` |

The same rule applies to the cookbook, internals, and the home page
(`src/index.md`).  If your language has no directory in `_translations/po/`,
[open an issue](https://github.com/yiisoft/docs/issues/new)  to request it.

## Translate a page

1. Open the `.po` file in a translation editor such as
   [Poedit](https://poedit.net/).
2. For each English string (`msgid`), enter the translation in
   `msgstr`. Leave `msgid` unchanged.  Compare each translation that has the
   fuzzy flag with the current English text.  Update the translation if
   needed, then clear the fuzzy flag.
3. Preserve Markdown formatting, link destinations, and code. In [GitHub
   alerts](014-docs.md#blocks), keep the marker and translate the
   message. To translate the label too, add it after the marker on the same
   line.  For example, use `> [!NOTE] Примечание` for a Russian
   note. Otherwise, VitePress displays the English label.
4. Save the `.po` file. If you work from a fork, [regenerate the pages
   locally](#generate-translations-locally)  and include the generated
   changes in `_translations/` and `src/` with your edits.
5. Commit your changes, push your branch, and open a pull request in
   `yiisoft/docs`.

The [Update translations
workflow](https://github.com/yiisoft/docs/actions/workflows/translate.yml)
runs on pull requests that change files in `_translations/`. It can push
generated changes to branches in `yiisoft/docs`, but usually has read-only
access to forks. If it tries to push changes to a fork, the job can fail.
The workflow also runs when changes to `src/` or `_translations/` reach
`master`.

## Translate changes to the English source

If your pull request changes only English Markdown, the workflow updates the
`.po` files after the merge.  Wait for the workflow to finish, pull the
latest `master`, and submit the translations in a separate pull request.

To include both changes in one pull request, generate the translations
locally after editing the English source.  Edit the updated `.po` files,
then generate the translations again and commit the results.

## Generate translations locally

You need Docker, Make, Bash, and a version of `readlink` that supports
`-f`.  From the repository root, run `readlink -f .` and check that it
prints the absolute path to the repository.  If your version of macOS lacks
this option, install GNU Coreutils with `brew install coreutils` and run
`export PATH="$(brew --prefix coreutils)/libexec/gnubin:$PATH"` in the same
terminal.

With Docker running, run `make po4a` from the repository root. Review the
generated changes with `git status`.
