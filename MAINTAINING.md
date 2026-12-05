# Maintaining this repo

## The Locize skills have a copy on the MCP server

The Locize MCP server serves the three Locize skills over MCP (`locize-mcp-server/skills/<name>/SKILL.md`), so a client without this plugin gets them too. A change to a skill here goes there as well.

- `locize-translation-conventions`: the server's copy differs in one line only (it says to use the `i18next-localization` skill "if it is installed"). `CONVENTIONS.md` carries the same rules in shorter words (Gemini loads it, and users copy it into their own files), so a rule change goes there too.
- `locize-best-practices`: the server's copy is identical. Its rules come from the Best practices page of the Locize docs (`/docs/best-practices`), so a rule changed on that page changes both copies, the section "Setting Locize up" in `CONVENTIONS.md` and step 7 of i18next-cli's agent prompt (`src/localize/agent-prompt.ts`, Locize only) where it touches rules 1, 2, 3 or 4.
- `locize-sync-translation-files`: the server's copy is identical. Its commands follow locize-cli (options and defaults in `src/cli.js`, what `sync` and `download` write and delete in `src/sync.js` and `src/download.js`, the path masks and Android's language codes in `src/parseLocalLanguage.js` and `src/localPaths.js`) and the docs pages Getting started and locize-cli (`/docs/getting-started`, `/docs/integration/cli`), so a changed option, default or first-import command there changes both copies and the section "Syncing existing translation files" in `CONVENTIONS.md`.

A skill change ships with a new plugin version: raise `version` in every manifest, as listed in the next section.

## Refresh the vendored `i18next-localization` skill

The skill's source of truth is [i18next/i18next-cli](https://github.com/i18next/i18next-cli/tree/main/skills/i18next-localization), where its drift-guard tests live. After a skill change there, run this from the repo root, then raise `version` in every manifest (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` twice, `plugin.json`, `gemini-extension.json`):

```bash
BASE=https://raw.githubusercontent.com/i18next/i18next-cli/main/skills/i18next-localization
DEST=skills/i18next-localization
curl -fsSL "$BASE/SKILL.md" | sed -e 's/from=i18next_cli__skill/from=locize_plugin__skill/' -e '/^allowed-tools:/d' > "$DEST/SKILL.md"
curl -fsSL "$BASE/references/stacks.md" > "$DEST/references/stacks.md"
curl -fsSL "$BASE/references/icu-mf2.md" > "$DEST/references/icu-mf2.md"
grep -n allowed-tools "$DEST/SKILL.md"   # must print nothing
claude plugin validate .
```

Two edits, nothing else:

- The attribution tag becomes `locize_plugin__skill`, so sign-ups through this plugin are counted apart from the upstream skill.
- The `allowed-tools` line goes. The Claude plugin directory accepts pre-approved tools beyond Read, Grep, Glob and LS only from Verified organizations, so Claude Code asks before each `npx i18next-cli` run unless the user has allowed it.

## Files the Claude plugin directory accepts

The whole repo is the plugin, so every file in it ships with the plugin. From an organization that isn't Verified, the directory refuses the version if any file breaks these rules:

- Only Markdown, text, JSON, YAML and PNG, JPEG, GIF, WebP or ICO images, each with its extension; `LICENSE`, a README, `.gitignore` and the plugin icon are the exceptions. 1.0.2 was refused with `.cursorrules` as the only file without one.
- No scripts or other programs, and nothing that starts with `#!`.
- No `package.json`, lockfile, `.npmrc` or other package-manager configuration.
- In `.claude-plugin/`, only `plugin.json`, `marketplace.json` and the plugin icon: the directory's check of 1.1.0 (2026-12-05) asked for the icon there. It is a copy of the logo in `assets/`, so change both together.
- No file names an image file, not even in prose: 1.1.1 was refused on 2026-12-05 because this file named the icon and the logo ("Image or font file that the plugin's code could run").
- No `CLAUDE.md`, `CLAUDE.local.md` or `AGENTS.md`, in any case and in any folder. 1.0.8 passed with `CLAUDE.md` and `AGENTS.md` on 2026-11-23 and was refused for them on 11-27, so the copy-in template is `CONVENTIONS.md`.

## Pushing during a review

Every push is checked again, with or without a version bump, and the result replaces the one under review: a docs-only push during the review of 1.0.8 sent it back to Needs changes. Push while a version is in review only when it has to change.
