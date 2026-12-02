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
