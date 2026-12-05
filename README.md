# Locize for AI agents

Conventions and setup for using [Locize](https://www.locize.com) from AI coding agents
(Claude Code, Cursor, VS Code, and any [MCP](https://modelcontextprotocol.io)-compatible
client) — so an agent translates, reviews, and lints terminology to your project's
standards, right in your editor.

There are four parts, and they live in two repos:

| | Where | What it covers |
|---|---|---|
| **Setting i18n up** | [`i18next-localization` skill](https://github.com/i18next/i18next-cli/tree/main/skills/i18next-localization) | Hardcoded strings → localized app |
| **Translating well** | this repo | Glossary, tone, translation memory |
| **Running Locize safely** | this repo | Keys, roles, saveMissing, CDN, backups |
| **Connecting existing files** | this repo | Translation files of other libraries (gettext, Android, iOS, Rails, next-intl, …) synced with locize-cli |

To install the setup skill:

```bash
npx skills add i18next/i18next-cli
```

It ships with [i18next-cli](https://github.com/i18next/i18next-cli) so it stays version-matched
to the commands it drives. The rest of this repo governs how Locize is set up and how the
translations are made afterwards.

## Install as a plugin

Everything in this repo, plus the `i18next-localization` skill and the Locize MCP server, ships
as one plugin. The MCP server authenticates via OAuth on first use (or a
[Personal Access Token](https://www.locize.com/docs/integration/api/keys#personal-access-tokens) if you
prefer to configure it by hand).

```bash
# Claude Code
/plugin marketplace add locize/locize-agents
/plugin install locize@locize

# GitHub Copilot CLI (reads the same plugin layout)
copilot plugin marketplace add locize/locize-agents

# Gemini CLI
gemini extensions install https://github.com/locize/locize-agents

# Cursor: Settings > Plugins > add from GitHub, or the Cursor Marketplace listing
```

What you get:

| Skill / server | What it does |
|---|---|
| `i18next-localization` | Hardcoded strings to a localized app (vendored from [i18next-cli](https://github.com/i18next/i18next-cli/tree/main/skills/i18next-localization); refresh as [MAINTAINING.md](./MAINTAINING.md) says) |
| `locize-translation-conventions` | Translate, review and lint terminology against the project's glossary, style guide and translation memory |
| `locize-best-practices` | Connect an app to Locize and take it live by the rules of the docs page Best practices: keys only on a server or in CI, the smallest role, saveMissing in development only, a published version on the CDN, backups, confidential texts |
| `locize-sync-translation-files` | Connect an app's existing translation files of a library other than i18next (next-intl, vue-i18n, Rails YAML, Android, iOS strings and String Catalogs, gettext, Java, .NET, Fluent, XLIFF, …) to Locize with locize-cli: the right `--format` and paths, a dry run, the first import, then `sync` and `download` |
| MCP server `locize` | `https://mcp.locize.app`: tools for translations, context (glossary, style guide, TM, screenshots), quality review and releases |

What the plugin runs and sends:

- The MCP server `locize` connects to `https://mcp.locize.app` after you sign in with OAuth, and reads and writes your Locize projects with your own permissions.
  Besides reading, its tools can:
  - **change** translations, languages, versions, namespaces and workspaces (`update_translations`, `report_missing_keys`, `add_language`, `change_languages`, `copy_language`, `add_version`, `copy_version`, `create_workspace`, `rename_namespace`); copying overwrites the target;
  - **delete** a namespace, a version or a language with all its translations (`delete_namespace`, `delete_version`, `remove_language`), and merge a workspace into its parent project (`merge_workspace`);
  - **publish** a version to the Locize CDN, from where your app loads it (`publish_version`);
  - **add a tenant** to a project, billed together with the parent from then on (`create_tenant`);
  - **use the project's AI credits** by starting an AI review (`start_ai_review`).

  Workspaces were called branches until Locize v3; `create_branch`, `merge_branch` and `list_branches` still work under their old names.

  They cannot pay, send messages or change who has access to an existing project; `create_tenant` adds a tenant to your bill, so the agent asks you first. The tools that overwrite, delete or publish are marked as destructive (MCP `destructiveHint`), and your agent asks before calling a tool you have not allowed. With a Personal Access Token, the `read` scope limits the server to the read tools.
- The `i18next-localization` skill has the agent run [i18next-cli](https://github.com/i18next/i18next-cli) with `npx`, which downloads it from the npm registry. When you choose to connect a Locize project, the CLI uploads your translation files to the Locize API (`api.locize.app`) with that project's API key and downloads translations from Locize; without Locize it works on your local files only.
- The `locize-best-practices` skill has the agent read your setup and, after a production build, run `grep` over the build output (file names only); to remove unused keys, it runs `npx i18next-cli extract`. Before a sync that deletes in Locize the keys your code no longer uses (`npx i18next-cli locize-sync`, `locize sync`), it runs a dry run and asks you first. It tells you what to change in Locize itself (keys, roles, backups, caching) instead of changing it.
- The `locize-sync-translation-files` skill has the agent run [locize-cli](https://github.com/locize/locize-cli) with `npx`, which downloads it from the npm registry. It uploads your translation files to the Locize API and writes the translations from Locize back into them, with the key or login you give it. A sync rewrites your files (comments are lost), can delete language folders in the path it is given, and deletes in Locize the keys you deleted in your source file; so the agent asks for a clean working tree, runs a dry run first and asks you before anything is deleted, and checks the files with `git status` and `git diff` after every run.
- Nothing else: no telemetry, no other services.

Privacy policy: <https://www.locize.com/privacy>. Support: <https://www.locize.com/support> or support@locize.com.

## Conventions

The plugin brings these rules as the `locize-translation-conventions` skill. For a tool
that reads a project instructions file instead, copy [`CONVENTIONS.md`](./CONVENTIONS.md)
into the file your tool reads: `AGENTS.md` (Cursor, Codex and others) or `CLAUDE.md`
(Claude Code). The Gemini CLI extension loads it by itself.

## Connect the Locize MCP server

The conventions assume your agent can reach the Locize MCP server:

```bash
# Claude Code
claude mcp add --transport http locize https://mcp.locize.app
```

For Claude Desktop, Cursor, VS Code, and other clients, add `https://mcp.locize.app`
as a custom MCP connector and complete the OAuth flow, or use a
[Personal Access Token](https://www.locize.com/docs/integration/api/keys#personal-access-tokens)
(`read` scope is enough for the context tools below). Full setup:
<https://www.locize.com/docs/integration/mcp>.

## The context tools these conventions use

All read-only, `read` scope:

| Tool | What it gives the agent |
|------|-------------------------|
| `get_glossary` | Approved & forbidden terms per language (`preferred` / `allowed` / `forbidden`) |
| `get_styleguide` | Tone, formality, audience, usage rules per language |
| `search_translation_memory` | Exact + fuzzy matches from prior translations |
| `get_screenshot_context` | The screenshot + region where a key appears |

## What the conventions tell the agent

- **Before translating or reviewing**, fetch context: use each glossary term's
  `preferred` value (never a `forbidden` one), apply the style guide's tone/formality,
  and reuse high-score translation-memory matches. Pull screenshot context when a string
  is ambiguous.
- **For pull-request terminology lint** (no translation needed): call
  `get_glossary(languages: "<source>")` and flag any new/changed source string that
  contains a `forbidden` term, suggesting the language's `preferred` term instead.
- Matching against source text is the agent's job — terms are returned verbatim (case as
  stored).

See [the skill](./skills/locize-translation-conventions/SKILL.md) for the full rule text.

## Localizing an app end-to-end

The conventions above assume an existing Locize project. To take an app from hardcoded
strings to fully localized (detect → instrument → extract → connect to Locize →
AI-translate → download), install the skill:

```bash
npx skills add i18next/i18next-cli --skill i18next-localization
```

Then just ask: *"add i18n to this project"*. The skill drives
[i18next-cli](https://github.com/i18next/i18next-cli), which does AST-based string
wrapping rather than having the agent edit files by hand, routes per-stack via
[`references/stacks.md`](https://github.com/i18next/i18next-cli/blob/main/skills/i18next-localization/references/stacks.md),
and covers ICU MessageFormat and MF2 projects via
[`references/icu-mf2.md`](https://github.com/i18next/i18next-cli/blob/main/skills/i18next-localization/references/icu-mf2.md).

Without the skill, the same flow is one command:

```bash
npx i18next-cli localize                      # interactive
npx i18next-cli localize --print-agent-prompt  # paste into any agent
```

The printed prompt is version-matched to the installed CLI. Regenerate it from the command
rather than keeping a copy, so it never drifts from what the CLI actually does. The skill
follows the same rule: it tells the agent to run `--print-agent-prompt` instead of
embedding a snapshot of the steps.

More: [launch post](https://www.locize.com/blog/i18next-cli-localize?from=locize-agents_readme__localize)
· [CLI docs](https://www.locize.com/docs/integration/cli?from=locize-agents_readme__localize).
