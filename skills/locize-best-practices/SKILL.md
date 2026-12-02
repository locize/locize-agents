---
name: locize-best-practices
description: "Rules for connecting an app to Locize safely and taking it live: API keys and personal access tokens only on a server or in CI (never in client code, a VITE_, NEXT_PUBLIC_, PUBLIC_, NUXT_PUBLIC_ or REACT_APP_ variable, or the build output), each key with the smallest role, only the versions it needs and allowed IPs, saveMissing in development only, translations from the Locize CDN from a published production version with caching, backups switched on, unused keys removed, glossary and style guide in place before AI translation, confidential texts kept inside Locize. Use when setting up or configuring Locize in an app (i18next-locize-backend, locize-cli, sync in CI, saveMissing, CDN, versions), creating, storing or rotating a Locize API key, checking a build for a leaked key, preparing a go-live, or reviewing a Locize setup. Not for translating or reviewing strings (locize-translation-conventions); adding i18n to an app is the i18next-localization skill, and once it connects Locize these rules apply."
---

# Locize best practices

Rules for an app whose translations live in [Locize](https://www.locize.com). Apply them while
you set Locize up (i18next-locize-backend, locize-cli, `npx i18next-cli locize-sync`, CI) and
when you review such a setup. Some steps can only be done in the Locize app (keys, roles,
backups, caching, providers): tell the user what to do there instead of skipping them.

With the Locize MCP server (`https://mcp.locize.app`), `list_projects(projectId)` shows the
project's CDN type (`cdnType`) and its versions in `vers`, each with `autoPublish`,
`privatePublish` and `cacheControlMaxAge`: check rules 3, 4 and 8 there instead of guessing.
The server acts with the user's rights, and its tools can change, delete and publish
translations: ask before you call one that does.

## 1. Keys only on a server or in CI

An API key (`lz_api_…`; one created before that prefix is a plain UUID) or a personal access
token (`lz_pat_…`) in the app's client code is visible to every visitor. If it can write,
anyone can change the translations.

- The app does not need a key to load translations: in the browser, i18next-locize-backend
  gets `projectId` and `version`, no `apiKey`. Public versions come from the CDN.
- A private version (`private: true` in the backend options) is downloaded with a key, so on
  a server only.
- Build tools copy environment variables into the browser bundle by their name: `VITE_*`
  (Vite: React, Vue, Svelte, …), `NEXT_PUBLIC_*` (Next.js), `PUBLIC_*` (Astro, SvelteKit),
  `NUXT_PUBLIC_*` (Nuxt), `REACT_APP_*` (Create React App). Never give a key such a name in an
  environment file a production build reads. Use a name without the public prefix (for
  example `LOCIZE_API_KEY`) and read it only on the server, in build scripts or in CI. In
  CI, keep it in the CI system's secrets, not in a committed file.
- After a production build, search its output folder (`dist/`, `build/`, `.next/static/`, …):

  ```bash
  grep -rlE "lz_(api|pat)_" dist/
  ```

  It lists the files, not the lines, so a key's value stays out of the output. No result
  means no key with these prefixes in the bundle. For a key without the prefix, search for
  the key itself.
- If you find a key in client code, in a public variable of a file a production build reads,
  or in the build output, stop and tell the user. Once deployed or pushed it counts as leaked,
  and moving it out of the code does not undo that: the user deletes the key in the project's
  settings and creates a new one (a personal access token: revoke it under
  **Profile › Access tokens**).
- Never write a key's value into a file that is committed, or into your answer.

## 2. Keep each key narrow

When the user creates a key for the app, for CI or for you, recommend:

- **The smallest role:** `read only` where the key only downloads; `user` where it writes
  translations (such a key can also delete and rename namespaces and copy and publish
  versions); `admin` only where it adds or removes languages or versions, works with
  workspaces or tenants, or invites members.
- **Only the versions it needs,** for example only the version CI publishes.
- **Allowed IP addresses:** limit the key to the server or the CI. A list of allowed origins
  does not protect a key: whoever has the key sets the `Origin` header.
- **Rotation:** create a new key, deploy it, then delete the old one.

For the MCP server, a personal access token with the `read` scope is enough while you only
read. With an IP or origin limit on that token, the MCP tools that go through the API (such
as `update_translations` and `report_missing_keys`) stop working, as those calls come from
Locize's servers; an origin limit stops every tool in a client that sends no `Origin`.

## 3. saveMissing in development only

saveMissing sends the keys the code uses but Locize does not have yet. It needs a key that
writes, so it belongs in development, where the key stays on the developer's machine. In
production every visitor's browser would need that key (rule 1).

- Set `saveMissing` and the backend's `apiKey` only in a development build, never in
  production. Put the development key in an environment file that only the development server
  reads and check that the file is git-ignored: `.env.development.local` for Vite (Astro and
  SvelteKit too), Next.js and Create React App; not `.env`, `.env.local` or `.env.production`,
  which a production build reads.
- In the browser, i18next-locize-backend sends missing keys from `localhost` only
  (`allowedAddOrUpdateHosts`); do not add a production host to it. On a server (SSR, Node) it
  has no host check, so there the environment alone decides.
- Keep **Auto publish** on for the version saveMissing writes to (`autoPublish` in `vers`),
  and on the Standard CDN (`cdnType: "standard"`) set `noCache: true` in the backend options
  (set for you when i18next's `debug` is on). Otherwise the app loads a file without the keys
  it already sent (on the Standard CDN up to an hour old), sends them again, and Locize
  answers with a 412 error ("nothing was missing").

## 4. Deliver through the CDN

- **A version for production:** in production the app loads a version the team publishes on
  purpose (for example `production`), not `latest`, which by default publishes every change.
  Set the backend's `version` by environment. If the project has no such version, tell the
  user; creating one (`add_version`) or publishing (`publish_version`) changes the project,
  so ask first.
- **Caching** on that version keeps load times short. On the Pro CDN (`cdnType: "pro"`) it is
  a cache duration in the version's settings (`cacheControlMaxAge` in `vers`): if it is 0 or
  missing, tell the user. The Standard CDN caches for an hour, which cannot be changed.

## 5. Switch backups on

A backup is the way back when content was deleted or overwritten. It runs only once the
project has a backup plan, chosen in the project's add-ons in the organization: the standard
backup is included from Professional on, a paid add-on on Starter, Starter Plus and Growth,
none on Free. The schedule is set in the project's settings. You cannot see or change this:
remind the user once.

## 6. Remove unused keys

- `npx i18next-cli extract` drops the keys the code no longer uses from the translation
  files. Keep dynamic keys (``t(`status.${s}`)``) with `preservePatterns`.
- A sync then deletes them in Locize as well, in every language: `npx i18next-cli locize-sync`
  unless it runs with `--changed-only`, `locize sync` unless it gets `--skip-delete true`.
  Run a dry run first (`npx i18next-cli locize-sync --dry-run`, `locize sync --dry true`),
  show the user the keys it would remove, and sync only after they agree.
- locize-cli reads `~/.locize` and `./.locize` before the environment variables, so a
  `locize sync` may reach another project. Name it on the command line:
  `--project-id <id> --ver <version> --api-key "$LOCIZE_API_KEY"`.
- Where the code does not show every key (several apps on one project), usage is reported
  instead: [locize-lastused](https://github.com/locize/locize-lastused) records when a key was
  last used; the editor's **Last used** filter and issue 303 then show keys unused for a long
  time. Run it on development (by default only on `localhost`), or on a staging only your team
  can reach (behind a login or VPN), with `allowedHosts: ['<staging host>']`. It needs a key
  with the `user` role, and that key is in the staging bundle (rule 1): limit it to the version
  lastused reports to (rule 2). On a staging anyone can open, also limit it to the staging
  origin (**Allowed origins**): that keeps other websites from using it, not a script, which
  sends any `Origin` or `Referer`. A key never reported is unknown, not unused: never delete
  a key for that reason alone.

## 7. Give the AI context before it translates

An AI translation is as good as what it knows about the product. Before the user translates
a whole language with AI (Locize's automatic translation, `--auto-translate true`), check
with `get_glossary` and `get_styleguide` what the project has, and suggest what is missing:

1. **Glossary:** product terms and their approved translations.
2. **Style guide:** tone, formality, audience, per language where needed, and the language
   mapping (`pt` to `pt-BR`).
3. **Context:** a description for every ambiguous key, such as "Close" or "Post". The AI
   reads the description and the character limit, not the key name or a screenshot.
4. **Quality estimation with the Review AI workflow:** AI translations of low confidence wait
   as proposals in the review workflow.
5. **One language first:** translate it, have a native speaker check a sample, adjust
   glossary and style guide, then the other languages.

When you translate or review strings yourself, follow the `locize-translation-conventions`
skill.

## 8. Keep confidential texts inside Locize

When the user says some texts must not leave Locize (an unreleased product, confidential
content), go through each way out and tell the user what to change:

- **Publishing:** the CDN serves published files to anyone with their URL. Publish such a
  version privately on the Pro CDN (`privatePublish`; the download needs a key, so on a
  server, rule 1), or keep it unpublished and bundle the files into the app with
  `locize download --unpublished true` (private downloads, Growth plan or higher).
- **Machine and AI translation:** every provider gets the source text, Locize AI and Locize MT
  included, and keys nothing else translated go to Google Translate and MyMemory as a last
  resort. Turn automatic translation, AI review and quality estimation off for such texts, or
  send them only to an OpenAI-compatible endpoint the user runs, with Locize AI and Locize MT
  off. That endpoint must use https and be reachable from the internet: Locize's servers call
  it, and so does each translator's browser. Do not call `start_ai_review` on such a project.
- **Ordering:** a translation order sends the texts to the partner who translates them.
- **Slack:** `/locize get` and `fetch` show values, unpublished ones too, to anyone in the
  connected Slack workspace. Leave Slack unconnected for such projects.
- **Your own reads:** what the MCP tools return goes to the model provider of the agent that
  reads it, so to yours too, and so do the translation files in the repository. On such a
  project, read these texts only when the user asks you to.

## Setting i18n up from scratch

If the app has no i18next setup yet, first use the `i18next-localization` skill if it is
installed, or run `npx i18next-cli localize --print-agent-prompt` and follow the printed
steps; apply these rules where they connect Locize.
