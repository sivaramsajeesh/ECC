---
name: ecc-codex
description: >-
  Install, verify, and operate ECC (Everything Claude Code) in Codex CLI using the
  native plugin lifecycle, .agents/skills/ auto-discovery, .codex/config.toml MCP
  baselines, and Codex-compatible hooks. Use when configuring ECC for Codex,
  auditing Codex skill compatibility, or resolving plugin cache dependency issues.
origin: ECC
---

# ECC for Codex CLI

Operate ECC natively inside OpenAI Codex CLI via the `.codex-plugin/plugin.json`
bundle, `.agents/skills/` discovery, `.codex/config.toml`, and `hooks/codex-hooks.json`.

## When to Activate

- Installing, upgrading, or verifying `ecc@ecc` in Codex CLI
- Configuring `.codex/config.toml` MCP servers or multi-agent roles in `.codex/agents/`
- Debugging Codex 0.164.0 plugin cache dependency or symlink rejections
- Checking whether a skill in `skills/` is safe to project into `.agents/skills/`

## Core Concepts

- **Native plugin**: `.codex-plugin/plugin.json` exposes `./skills/`, `./.mcp.json`, and `./hooks/codex-hooks.json`.
- **Skills discovery**: Codex auto-loads skills from `.agents/skills/<name>/SKILL.md` paired with `agents/openai.yaml`.
- **Hooks trust**: Codex enables only a reviewed `SessionStart` subset in `hooks/codex-hooks.json`; users must explicitly review and trust hooks in `/hooks`.
- **Multi-agent roles**: Enabled via `[features] multi_agent = true` in `.codex/config.toml` with role TOMLs in `.codex/agents/` (`explorer.toml`, `reviewer.toml`, `docs-researcher.toml`).

## Code Examples

Install or refresh the native Codex plugin:

```bash
codex plugin marketplace add sivaramsajeesh/ECC
codex plugin marketplace upgrade ecc
codex plugin add ecc@ecc
codex plugin list --json
```

Validate Codex plugin cache dependencies (and avoid symlink rejections on Codex 0.164.0+):

```bash
node scripts/codex/check-plugin-cache.js --version "<installed-version>"

# If installing dependencies inside the confirmed cache directory:
npm ci --omit=dev --ignore-scripts --no-audit --no-fund --no-bin-links
```

Lint skills for Codex host compatibility before committing:

```bash
node scripts/ci/validate-skill-host-compat.js --inventory
```

## Anti-Patterns

- **Do not use `$CLAUDE_PROJECT_DIR`, `$CLAUDE_PLUGIN_ROOT`, `$CLAUDE_SKILL_DIR`, `$CLAUDE_SESSION_ID`, or `$ARGUMENTS` in executable bash fences** — Codex leaves them as literal text; use `$(pwd)` or explicit paths.
- **Do not add `origin:` or `version:` frontmatter to `.agents/skills/` copies** — strip them on Codex projections.
- **Do not map Claude's 4 hook profiles (`off | minimal | standard | strict`) onto Codex** — Codex uses explicit per-definition trust in `/hooks`.
- **Do not use the deprecated `scripts/sync-ecc-to-codex.sh`** to repair a native plugin install.

## Best Practices

- Prefer `codex plugin` commands over manual file syncing into `~/.codex`.
- Pair every new `.agents/skills/<name>/SKILL.md` with an `agents/openai.yaml` interface file.
- Run `node scripts/ci/validate-skill-host-compat.js` before `npm test` after adding or editing skills.

## Related Skills

- `skill-host-compat` — Lint skills for Codex/Cursor-safe frontmatter and variables
- `configure-ecc` — Guided ECC configuration across harnesses
- `ecc-guide` — Navigate ECC's live repository surface
