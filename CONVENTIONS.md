# Locize translation conventions

This project's translations live in [Locize](https://www.locize.com), reachable via the
Locize MCP server (`https://mcp.locize.app`). When translating, reviewing, or editing
user-facing strings, use the Locize **context tools** (read-only, `read` scope) so output
matches the project's terminology, voice, and prior decisions.

## Before translating or reviewing a string

1. **`get_glossary(projectId, languages: "<source>,<target>")`** — per concept, per
   language: `preferred` (use this), `allowed` (acceptable), `forbidden` (never use).
   Emit the `preferred` target term; never a `forbidden` one.
2. **`get_styleguide(projectId, languages: "<target>")`** — follow `tone`, `formality`,
   `targetAudience`, usage/localization rules. Use `guides.<target>` if present, else
   `guides.__all`.
3. **`search_translation_memory(projectId, source, sourceLanguage, targetLanguages)`** —
   reuse a high-`score` `target` (≈1 is exact) instead of writing a new translation.
4. **`get_screenshot_context(projectId, namespace, key)`** — when a string is ambiguous,
   look at where it appears and the space available before deciding.

## Reviewing a PR for terminology drift (no translation needed)

Call `get_glossary(projectId, languages: "<source>")` and flag any new/changed **source**
string that contains a `forbidden` term; suggest the `preferred` term as the fix.

## Localizing an app end-to-end (no i18next setup yet)

For localizing an app from scratch (hardcoded strings, no i18next setup), run
`npx i18next-cli localize --print-agent-prompt` and follow the printed steps —
detect → instrument → extract → connect to Locize → AI-translate → download. The prompt
is version-matched to the installed CLI; regenerate it from the command instead of
keeping a copy here.

## Syncing existing translation files (an app without i18next)

For an app whose translations already live in files of another library (gettext `.po`,
Android `strings.xml`, iOS `.strings` and `.xcstrings`, Rails YAML, next-intl or vue-i18n
JSON, Java `.properties`, .NET `.resx`, …), use locize-cli 12.13.4 or later
(`npx locize-cli --version`): `sync` sends the source language's keys and writes every
language back into the files, `download` only writes. The skill
`locize-sync-translation-files` has the formats, the path masks and the traps.

- The project's source language has exactly the code of the source files (`en` is not
  `en-US`): otherwise rename the source language in Locize or the files, never add the
  files' code as a further language (the sync would take them for that language's
  translations). A `.locize` in the repository root names the project ID, never a key.
- A sync writes every file anew (comments are lost), and a mask with a language folder
  deletes the other language folders in `--path`: a clean working tree first, a dry run
  (`--dry true`), then `git status` and `git diff` after the run.
- The first import only: `--languages <source>,<target>,… --reference-language-only false
  --auto-translate false`. Later syncs without `--reference-language-only false`, or they
  delete in Locize the translations the files lack.
- A source file without a language code (Android's `values/`, Java's
  `messages.properties`, .NET's `Strings.resx`): its own mask with
  `--reference-language-path-mask`, beside `--path-mask` for the other languages, and the
  namespaces named with `--namespace` (`strings`, `messages`), or every file in that folder
  would count.
- In CI, a release build downloads the target languages only (`download --languages
  <target>,…`), so the source file stays as committed.
- Keys deleted in the source file are deleted in Locize in every language: show the dry run
  to the user first.

## Setting Locize up

- API keys and personal access tokens only on a server or in CI: never in client code, in a
  `VITE_`, `NEXT_PUBLIC_`, `PUBLIC_`, `NUXT_PUBLIC_` or `REACT_APP_` variable in a file a
  production build reads, or in the build output (`grep -rlE "lz_(api|pat)_" dist/` lists no
  file).
- Each key with the smallest role (`read only`, `user`, `admin`), only the versions it needs,
  and allowed IP addresses (not on the token your MCP client uses: the tools that go through
  the API stop working with it).
- saveMissing in development only; in production the app loads a version published on purpose
  from the CDN, not `latest`.
- The full rules: the Best practices page of the Locize docs (`/docs/best-practices`).

## Rules

- Use `preferred` terms; treat `forbidden` terms as never-allowed.
- Matching terms against text is your job: terms are verbatim (case as stored). Match
  case-insensitively for lowercase terms; respect case for proper nouns.
- Don't guess terminology or tone — fetch it. Empty result = no glossary/style guide
  configured; fall back to sensible defaults and say so.
- These tools are read-only; pushing keys/updates uses `report_missing_keys` /
  `update_translations` (`write` scope).
