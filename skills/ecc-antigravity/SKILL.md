---
name: ecc-antigravity
description: >-
  Install, verify, troubleshoot, and use ECC (Everything Claude Code) natively in
  Google Antigravity 2.0 via the project-local .agents/ layout. Use when setting up
  ECC for Antigravity, migrating from legacy .agent/ installs, or debugging
  Antigravity rules, workflows, skills, agents, and hooks.
origin: ECC
---

# ECC for Antigravity 2.0

Manage and use ECC's native Google Antigravity 2.0 target, which installs rules,
workflows, skills, and custom agents into the project-local `.agents/` directory.

## When to Activate

- Installing or updating ECC in a workspace for Antigravity 2.0
- Migrating a legacy `.agent/` installation to `.agents/`
- Verifying why Antigravity rules, workflows, skills, or custom agents are not loading
- Checking `.antigravity-plugin/hooks.json` (`ecc-guardrails`) behavior

## Core Concepts

ECC maps canonical repository assets into Antigravity's `.agents/` structure:

| ECC Source | Antigravity Destination | Notes |
|---|---|---|
| `rules/` | `.agents/rules/` | Common rules get `trigger: always_on`; language rules get `trigger: glob` |
| `commands/` | `.agents/workflows/` | User-invoked slash workflows |
| `skills/<name>/` | `.agents/skills/<name>/` | Must contain `SKILL.md` |
| `agents/<name>.md` | `.agents/agents/<name>.md` | Model tiers mapped to `flash`/`pro`; tools mapped to Antigravity equivalents |

Install state is tracked in `.agents/ecc-install-state.json`.

## Code Examples

Install ECC for Antigravity from the target project root:

```bash
# Minimal profile via npm
npx ecc-universal@2.2.3 install --profile minimal --target antigravity
```

Or from a local ECC checkout (PowerShell):

```powershell
$EccRoot = "C:\path\to\ECC"
& "$EccRoot\install.ps1" --profile minimal --target antigravity
& "$EccRoot\install.ps1" --target antigravity typescript python
```

Verify installation and preview maintenance operations:

```bash
node "$ECC_ROOT/scripts/list-installed.js" --target antigravity
node "$ECC_ROOT/scripts/doctor.js" --target antigravity
node "$ECC_ROOT/scripts/repair.js" --target antigravity --dry-run
```

## Anti-Patterns

- **Do not copy ECC's root `.agents/` directory wholesale** — that tree is Codex packaging with Codex-specific metadata.
- **Do not manually rename legacy `.agent/` to `.agents/`** — `.agents/ecc-install-state.json` tracks absolute managed paths; rerun the installer to migrate safely.
- **Do not omit `trigger:` frontmatter on rules** — rules without `trigger: always_on`, `glob`, or `model_decision` sit on disk without loading.
- **Do not emit unmapped Claude tool names in `.agents/agents/*.md`** — invalid tool identifiers can hang custom-agent execution.

## Best Practices

- Start a new Antigravity conversation after installing or editing skills so the skill inventory refreshes.
- Keep `SKILL.md` concise and place bulky reference material under `references/`.
- Run `doctor.js --target antigravity` after upgrades or manual `.agents/` edits.

## Related Skills

- `ecc-guide` — Explore ECC's live catalog of skills, commands, agents, and profiles
- `configure-ecc` — Conversational ECC setup and reconfiguration
- `skill-host-compat` — Cross-host skill compatibility checks
