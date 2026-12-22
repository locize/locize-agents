---
name: locize-sync-translation-files
description: "Connect an app's existing translation files to Locize with locize-cli when the app does not use i18next: recognize the library and file format (next-intl, react-intl, vue-i18n, Rails YAML, Android strings.xml, iOS .strings and .xcstrings, gettext .po, Laravel, Symfony, Java .properties, .NET .resx, Fluent, XLIFF and the others locize-cli reads), choose --format, --path and --path-mask, and run the first import and the later locize sync and locize download, locally and in CI, so the files stay in the repository and Locize holds the translations. Use when the app already has translation, locale or language files and the user wants to connect, upload, import, sync or download them with Locize, for example \"connect our existing locale files to Locize\", \"sync my .po files with Locize\", \"push our strings.xml to Locize\". Not for an app without translations or one on i18next (i18next-localization), nor for translating strings (locize-translation-conventions); keys and roles are in locize-best-practices."
---

# Sync existing translation files with Locize

For an app whose translations already live in files and that does not use i18next.
[locize-cli](https://github.com/locize/locize-cli) connects the files to a Locize project:
`sync` sends the keys of the source language and writes every language back into the files,
`download` only writes. The files stay in the repository, the app reads them as before, and
Locize holds the translations.

- The app uses i18next (`i18next`, `react-i18next`, `next-i18next`, …): use the
  `i18next-localization` skill if it is installed, or `npx i18next-cli locize-sync`.
- Keys and roles: the `locize-best-practices` skill, rules 1 and 2; deleting keys in Locize:
  its rule 6. Translating strings: the `locize-translation-conventions` skill.

Run the CLI as `npx locize-cli <command>`: this skill needs locize-cli 12.14.2 or later
(`npx locize-cli --version`; an older copy in the project or in npx's cache: use
`npx locize-cli@latest`) and Node.js 22 or later; without Node.js (an Android, iOS or Ruby
CI), its README has a binary. Give every option a value (`--dry true`, not `--dry`). Write
`--ver` for a Locize version, never `--version`, which prints the CLI's version.

## 1. Recognize the files

Find the files and the library that reads them (`package.json`, `Gemfile`, `build.gradle`,
`*.csproj`, the Xcode project, `composer.json`), then the row. `--path` is the folder that
holds the translations and nothing else (`locales`, `config/locales`; Android: section 5),
never the repository root or `src` (section 3). The mask starts there and has no file extension;
without `--path-mask` it is `{{language}}/{{namespace}}`.

| Library or platform | Files | `--format` | `--path-mask` | i18n format in Locize |
|---|---|---|---|---|
| next-intl | `messages/en.json` | `json` | `{{language}}`, `--namespace messages` | MessageFormat v1 |
| vue-i18n, @nuxtjs/i18n | `locales/en.json` | `json` | `{{language}}`, `--namespace <name>` | vue-i18n |
| react-intl, FormatJS | `lang/en.json` from `formatjs extract --format simple` | `flat` | `{{language}}`, `--namespace <name>` | MessageFormat v1 |
| Rails, Ruby i18n | `config/locales/en.yml`, root `en:` | `yml-rails` (`.yaml`: `yaml-rails`) | `{{language}}`, `--namespace <name>`; `devise.en.yml`: `{{namespace}}.{{language}}` | i18n.js / Ruby i18n |
| Laravel | `lang/en/messages.php` | `laravel` | default | Other |
| Laravel JSON | `lang/en.json` | `flat` | `{{language}}`, `--namespace <name>` | Other |
| Symfony | `translations/messages.en.yaml` | `yaml-nested` (`.yml`: `yml-nested`; a flat file: `yaml`) | `{{namespace}}.{{language}}` | MessageFormat v1 for `+intl-icu` files, else Other |
| gettext (Django, Flask-Babel, PHP) | `locale/de/LC_MESSAGES/messages.po` | `po` | `{{language}}/LC_MESSAGES/{{namespace}}`, `--namespace <domain>` | i18next (v3 plurals) |
| Lingui | `locales/en/messages.po` | `po` | default, `--namespace messages` | MessageFormat v1 |
| iOS, macOS | `en.lproj/Localizable.strings` | `strings` | `{{language}}.lproj/{{namespace}}` | Other |
| Apple String Catalog | `Localizable.xcstrings`, all languages | `xcstrings` | `{{namespace}}` | Other |
| Fluent | `locales/en-US/main.ftl` | `fluent` | default | Fluent |
| Android | `res/values/strings.xml`, `res/values-de/` | `android` | section 5 | Android |
| Java | `messages.properties`, `messages_de.properties` | `properties` | section 5 | MessageFormat v1 |
| .NET | `Strings.resx`, `Strings.de.resx` | `resx` | section 5 | Other |
| Angular i18n | `messages.xlf`, `messages.de.xlf` | `xlf12` (`version="2.0"`: `xlf2`) | section 5 | MessageFormat v1 |

- Nested JSON or YAML (`{"Home": {"title": …}}`): `json` or `yaml-nested`. Flat keys that
  contain dots (`"app.title"`): `flat` or `yaml`, because `json` nests them on writing and the
  app no longer finds them.
- FormatJS: its default extract format (`{"id": {"defaultMessage": …, "description": …}}`)
  does not fit: the descriptions would go to Locize as texts. Only the `simple` format does.
- One folder, two patterns (Rails `en.yml` beside `devise.en.yml`): `{{language}}` reads only
  `en.yml`, `{{namespace}}.{{language}}` only `devise.en.yml`. Ask the user to rename `en.yml`
  to `app.en.yml` (Rails loads it the same way), then use the second mask.
- Laravel with PHP files and JSON files: two syncs, the PHP one with
  `--namespace <file>,<file>,…` (the PHP files' names); without it, it also writes the JSON
  namespace as a PHP file.
- gettext and Lingui: every `msgstr` of the source language's `.po` must be filled, or Locize
  receives empty source texts. With only a template (`messages.pot`), create it:
  `msgen messages.pot -o locale/en/LC_MESSAGES/messages.po` (GNU gettext).
- The others locize-cli reads: `xliff12`, `xliff2`, `xliff21`, `xliff22` (`.xliff`), `csv`,
  `xlsx`, `tmx`, `nested`, `po_i18next`.
- Not read by locize-cli: Flutter `.arb`, `.stringsdict`, Qt `.ts`, TOML, translations in
  JavaScript or TypeScript modules, vue-i18n `<i18n>` blocks in components. Say so; changing
  the format is the user's decision.
- The **i18n format** is a project setting (**Settings › General**): with the right one the
  editor offers each language its plural forms and the AI keeps placeholders and plurals
  intact. A new project starts on i18next. `list_projects(projectId)` shows it as
  `i18nFormat` (`icu` is MessageFormat v1, also `vuei18n`, `i18njs`, `android`, `fluent`);
  if it does not fit, tell the user to change it before the first import.

## 2. Check the project before the first run

With the Locize MCP server, `list_projects(projectId)` answers these; without it, ask the user.

- **Source language:** `referenceLanguage` must be the code of the source files in the path,
  exactly (`en` is not `en-US`, `pt-BR` is not `pt_BR`). If it is not, make them match
  before the first run and let the user choose how.
  - Rename the project's source language in the Locize app (an admin or manager: the
    language's menu in the project, **rename**, with **Rename in all versions** switched on
    where it shows; renamed in one version only, the project's source language stays and the
    new code becomes a further language). This leaves the app as it is, but changes the code
    for every other app that already loads the project from the CDN. Not possible in a
    tenant or a workspace.
  - Or rename the source files' folder or file to the project's code, which changes the
    code the app uses. In an `.xcstrings` catalog the code is inside the file, so only the
    first way fits there.
  - Adding the files' code to the project as a further language does not fix it. The sync
    then takes the source files for that language's translations, sends no source texts and
    can rewrite those files from what Locize has.
  - Where the project lacks the files' code, the first import (section 4) stops before any
    change, also with `--dry true` ("Stopped before any change"). Where the project already
    has that code, nothing stops it.
- **Languages:** every language of the files with the same code (`languages`). The sync
  creates a missing one only when it finds the language as a folder (`{{language}}/…`) or you
  name it with `--languages`, and only with a key that may (the admin role, or any key that
  writes while the project is still empty); `save-missing` creates none. Otherwise a language
  Locize lacks is skipped without a word.
- **CDN type:** on `cdnType: "pro"`, add `cdnType = pro` to `.locize` (below) or pass
  `--cdn-type pro`. A wrong one stops with "wrong cdnType".
- **Auto publish:** sync and download read the **published** translations. Sync against a
  version with auto publish (`autoPublish` in `vers`; `latest` by default); a version
  published on purpose, such as `production`, is copied from it and published, not synced.
  Without auto publish, the keys a sync sends are still unpublished when it writes the files
  back, so they disappear from the source file, even right after a publish. There, add
  `--unpublished true` (private downloads: Growth plan and up).

**Which project:** locize-cli reads `./.locize`, else `~/.locize`, before the environment
variables, and a home file may point at another project or endpoint. Put a `.locize` in the
repository root, with `projectId = <id>` (and `cdnType = pro`, `version = <name>` where
needed), never a key, and run the CLI from there. **The key:** on a developer's machine the
user runs `npx locize-cli login` once (a personal access token, used when no key is given);
in CI an API key in the CI secret `LOCIZE_API_KEY`. Never write a key's value into a file or
your answer. The sync needs a key that writes; one that adds languages needs the admin role
(`locize-best-practices`, rule 2).

## 3. What sync does to the files

Verified against locize-cli 12.14.2, before you run it:

- It writes **every language** back from Locize, the source too: keys sorted, written anew.
  Anything outside a key and its text is lost: comments, gettext `#:` and `#.` lines. Review
  the first diff with the user.
- A target-language file becomes what Locize has. A translation only in the file is gone
  from it, unless the first import sent it (section 4).
- Where the mask contains a folder (`{{language}}/…`), it deletes every folder in `--path`
  named like a language other than the source and writes the target languages anew. Other
  files in them go too (gettext's `.mo`), and with `--path src` so would `src/it/` or
  `src/ts/`. `--language`, `--languages` or `--namespace` skip that deletion.
- `--dry true` lists what would be sent to and deleted in Locize, and the source texts that
  would be replaced in the file (`N texts in en/common differ from Locize, your file would
  get the texts from Locize`). It writes nothing and does **not** list what else it would
  write into or delete from the files.

So: a clean working tree first (commit or stash, ask the user), then a dry run, then the run,
then `git status` and `git diff`. Restore what should not have changed (`git checkout -- <path>`)
and fix the command before the next run.

## 4. The first import

```bash
npx locize-cli sync --path <path> --format <format> [--path-mask "<mask>"] \
  [--reference-language-path-mask "<mask>"] [--namespace <name>] \
  --languages <source>,<target>,… --reference-language-only false --auto-translate false --dry true
```

- `--languages` lists every language of the files, the source first; it also creates the
  ones the project lacks (section 2). `--reference-language-only false` sends the
  translations the files already have, not only the source language. `--auto-translate false`
  keeps Locize from translating the new keys into every language, which would spend AI or MT
  credits and send the texts to providers. To bring the translations in as review proposals
  instead, add `--review true` (the review workflow must be on for those languages).
- Read the dry run. Every file must appear as `adding N keys in <language>/<namespace>`, as
  `nothing to update for <language>/<namespace>` (Locize already has its keys, or the file is
  empty), or, for a language the project lacks, as `language "<code>" exists locally but not
  in your locize project`: the run creates it; check that it is a real language with the
  right code.
  - `Stopped before any change` instead of these lines: no file of the source language
    matched. Either its code differs from the project's (section 2), or `--format`, the mask
    or a missing `--reference-language-path-mask` (section 5) does not fit the source file.
    The run changed nothing; fix the cause and run the dry run again.
  - In a project without keys, the source language needs its own `adding` line. Without
    one, the CLI did not read the source file as the source (section 2, or the causes
    above): stop.
  - No `adding` or `nothing to update` line at all: the CLI found none of the files (mask,
    path or source language). Never run it like that.
  - A file in none of these lines: the mask does not match it. Fix the mask; if none fits,
    leave that language out of `--languages`; the user imports its file once in the Locize
    app (**Import**) before the next sync, and the syncs after that write it. Until then keep
    the same `--languages` on every sync, or a sync empties that file. If it is the source
    file, the CLI cannot sync it: tell the user.
  - `would remove`: Locize already holds keys the files lack. Stop and ask.
- Then the same command without `--dry true`, and the diff check of section 3.
- Only for this first import, while Locize has no translations of its own:
  `--reference-language-only false` deletes in Locize every translation the local files
  lack, so a later run would delete the translators' work. To bring files from an agency
  in later, add `--skip-delete true`.

## 5. A source file without a language code

Android's `values/`, Java's `messages.properties`, .NET's `Strings.resx` and Angular's
`messages.xlf` have no code in their name. Give the source file its own mask with
`--reference-language-path-mask` and keep `--path-mask` for the other languages, in the first
import of section 4 and in every later sync and download. Name the namespaces with
`--namespace`: the source mask alone would take every file in its folder (Android's
`colors.xml`, a Spring `application.properties` with its secrets), and the CLI stops without
it. Android (`en` is the project's source language):

```bash
npx locize-cli sync --path app/src/main/res --path-mask "values-{{language}}/{{namespace}}" \
  --reference-language-path-mask "values/{{namespace}}" --namespace strings --format android \
  --languages en,de,pt-BR --reference-language-only false --auto-translate false --dry true
```

- Java: `--path src/main/resources --path-mask "{{namespace}}_{{language}}"
  --reference-language-path-mask "{{namespace}}" --namespace messages`. .NET:
  `{{namespace}}.{{language}}` and `{{namespace}}`, `--namespace Strings`. Angular: the same
  with `--namespace messages`; check the first diff around placeholders (`<x/>`).
- Android: folders with a region or a script carry Android's codes and stand for Locize's
  (`values-pt-rBR` is `pt-BR`, `values-b+sr+Latn` is `sr-Latn`): list Locize's codes in
  `--languages`. Strings marked `translatable="false"` are not sent, stay out of the target
  languages and stay in `values/strings.xml` as written (moved to the end of the file). If
  an older sync sent them to Locize, the next sync deletes them there (the dry run lists
  them): say so to the user.

## 6. After the first import

- **New or deleted source keys:** the first import's command without
  `--reference-language-only false`, `--auto-translate false` and `--dry true`: the same path
  options, `--languages` while a file waits for its import (section 4) and `--unpublished true`
  where section 2 needs it. New keys get translated if the project translates
  automatically. Keys deleted in the source file are deleted in Locize in every language:
  dry run first, show them to the user, and use `--skip-delete true` where they should stay
  (`locize-best-practices`, rule 6).
- **A changed source text:** not sent unless `--update-values true`; without it, the sync puts
  the text from Locize back into the file and names it (`N texts in en/common differ from
  Locize, …`). The CLI does not know which side changed, and `--update-values true` replaces
  the texts in Locize: ask the user when the change is not yours. Add `--auto-translate true`
  to have it translated again.
- **Translations into the files:** the sync writes them; `download` with the same path options
  only writes, and sends and deletes nothing. Commit the result like any other change.
- **In CI:** on a pull request, `sync --changed-only true` sends only the keys the branch
  changed and deletes none (`fetch-depth: 0` on GitHub Actions). Before a release build,
  `download` with `--languages` set to the target languages only, so the source file stays as
  committed and a key Locize has not published yet stays in the build (`.xcstrings` holds
  every language: sync the source before); a public version needs no key, a private one a
  `read only` key. Run all changes through one sync, not one per key.

When you are done, tell the user what changed in Locize (languages created, keys sent), what
changed in the files, and what they still do in the Locize app.
