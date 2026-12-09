# AGENTS.md — PocketShip Plugin & MCP Bundle

## 1. What This Is
- Distribution bundle for **PocketShip** (https://pocketship.build) — Ad Hoc iOS test builds for AI coding agents, signed with the developer's own Apple Developer account.
- Contains the Claude plugin (`claude-plugin/` with pure-CLI skill `claude-plugin/skills/pocketship/SKILL.md` and `claude-plugin/.claude-plugin/plugin.json`), the MCP registry manifest `server.json` (for `@pocketship/mcp`), and MCP config templates in `templates/{antigravity,codex,grokbot,openbot}`.
- Product code lives in the sibling repo `DevEverton/pocketship` (`../pocketship`); do not edit it from here.

## 2. Checks
- There is no build system, `package.json`, or automated test suite here.
- Validate JSON for `server.json`, `claude-plugin/.claude-plugin/plugin.json`, and the JSON templates (`templates/{antigravity,grokbot,openbot}/mcp.json`) with:
  `node -e "JSON.parse(require('fs').readFileSync('<file>','utf8'))"`
- Inspect `templates/codex/config.toml` and read the full diff before wrapping up.
- Keep `claude-plugin/skills/pocketship/SKILL.md` consistent with `packages/skill/SKILL.md` in `../pocketship`.

## 3. Error Contract
- `claude-plugin/skills/pocketship/SKILL.md` documents the `pocketship push --json` failure `category` values: `compile_error`, `missing_udid`, `signing_error`, `upload_error`, `config_error`, `unknown_error`.
- These originate in `packages/core/src/schemas.ts` in `DevEverton/pocketship` and must change together with `packages/skill/SKILL.md` there and this skill.

## 4. Release Checklist (Everton Only — Agents Prepare Bump in a PR)
- Bump `server.json` `version` and its `@pocketship/mcp` package `version` pin (currently both `0.1.1`) and `claude-plugin/.claude-plugin/plugin.json` `version` (currently `0.1.3`).
- Drift note: the main repo's CLI/MCP/core are at `0.2.0`, so `server.json` and its package pin have drifted.
- MCP registry submission, Claude plugin directory submission, `npm publish`, and tag pushes are Everton's only.
- After release, Everton or an agent verifies `npm view @pocketship/mcp version` and the MCP registry listing.

## 5. Forbidden Without Everton's Explicit OK (For That Single Run)
- Merge, tag push, `npm publish`, MCP registry or Claude plugin directory submission, or any deploy.
- Never run `pocketship push`, `pocketship devices`, `pocketship watch --install|--uninstall`, or MCP `ship_ios_preview` (they sign with Everton's Apple account, upload to production, and notify his iPhone); never touch `~/.pocketship`.
- Never read or print secrets (`.env*`, `.dev.vars`, `~/.pocketship/config.json`, `~/.pocketship/asc.json`, `~/.asc`, `.p8`/`.p12`/`.mobileprovision`, certificates, Keychain).
- Never widen what the skill or templates let an agent do on the user's Mac without flagging it.

## 6. Conventions
- One slice per branch: start on a new branch, check `git status` first, open a PR, and stop; never stash, reset, or discard what is not yours.
- Never create worktrees, fresh clones, or new folders, and never work in `/tmp`.
- This folder is iCloud-synced and grows duplicates like `name 2.ext`: never stage or commit them.
- Public wording — say: "Ad Hoc test build", "skip the TestFlight wait during development", "preview local builds on your registered iPhone", "signed with your own Apple Developer account".
- Public wording — never say: "bypass Apple", "skip the App Store", "sideload", "App Store alternative", or "share with anyone".

## 7. Routing
- Everything here (JSON, markdown, skill text, templates) goes to `agy`.
- Use Claude Code only for Swift or the iOS build/signing pipeline in the main repo (`DevEverton/pocketship`).
