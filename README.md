# opencode-optimizer

A static project configuration optimizer for OpenCode.

`opencode-optimizer` scans visible project files, project OpenCode configuration, project-local skills, and safe read-only OpenCode CLI output to produce evidence-based project-level optimization suggestions.

It is designed to identify unnecessary MCP / skill loading visible from the current project, lower permission friction, catch common project config pitfalls, and generate patch-oriented recommendations without reading or modifying the high-risk global config file `~/.config/opencode/opencode.jsonc`.

## Why this exists

OpenCode projects can inherit configuration from outside the project. That is convenient, but unrelated MCP servers, skills, providers, or permissions may become visible in a project. Because the main global config file can contain secrets, this skill does not read `~/.config/opencode/opencode.jsonc`; it uses OpenCode CLI output such as `opencode mcp list` instead.

This skill helps answer questions like:

- Which MCP servers are actually loaded in this project?
- Which MCPs or skills are unrelated and should be disabled in this project config?
- Which inherited or CLI-visible MCPs should be masked with project-level `enabled: false`?
- Are there risky or noisy permission settings?
- Are my model, provider, watcher, and custom command settings reasonable?
- Are there obvious config health issues before I generate a project `opencode.jsonc`?

## Scope

This skill is intentionally focused on static and visible project configuration.

It analyzes:

- project OpenCode config only
- project-local skills only
- MCP server status from `opencode mcp list`
- project structure and common manifest files
- `AGENTS.md`, `CLAUDE.md`, and static `instructions` references at a lightweight level
- providers, models, permissions, watcher settings, compaction, project agents, project commands, and custom tools
- read-only OpenCode CLI output such as `opencode mcp list`

It does **not** read or analyze:

- the high-risk global config file `~/.config/opencode/opencode.jsonc`
- secret values from auth, environment, MCP commands, or provider settings
- runtime session history
- actual token usage over time
- tool output pruning
- long-session compression
- memory retrieval
- real usage frequency
- deep AGENTS.md refactoring

Those should be handled by dedicated context or instruction-optimization skills.

## Key features

### MCP loading verification

The skill uses `opencode mcp list` when available to verify which MCP servers are actually loaded, disabled, connected, or failing in the current project.

This avoids reading `~/.config/opencode/opencode.jsonc` and avoids relying only on static config merge assumptions.

### Evidence-based recommendations

Every recommendation is tagged with evidence such as:

- `config`
- `cli`
- `structure`
- `manifest`
- `agents`
- `absence`
- `heuristic`

Low-confidence recommendations are not included in the patch section.

### Patch-first output

By default, the skill outputs a patch summary instead of a full `opencode.jsonc`.

It only generates a full config when explicitly requested.

### Global main config safety

The high-risk global main config file `~/.config/opencode/opencode.jsonc` is off-limits because it often contains credentials, MCP API keys, private command args, and local paths. This restriction targets that file specifically; other clearly safe global OpenCode resources may be inspected when useful, but secrets must never be printed.

If a CLI-visible MCP should be disabled for the current project, the skill does not edit global config. It recommends explicit project-level masks such as:

```jsonc
{
  "mcp": {
    "example-server": {
      "enabled": false
    }
  }
}
```

### Permission friction reduction

The skill avoids over-protective suggestions such as setting core tools to `ask`.

Instead, it prefers narrow, low-risk permission improvements and blast-radius based safety checks.

### Config health checks

The skill checks for common setup problems before suggesting patches, including:

- invalid JSON / JSONC
- missing `$schema`
- duplicate or suspicious config keys
- deprecated `tools` config mixed with `permission`
- secrets embedded directly in MCP commands
- model names that do not follow `<provider>/<model>` shape
- broad `external_directory` permissions

## Installation

Clone or copy this skill into your OpenCode skills directory.

For a global install:

```bash
mkdir -p ~/.agents/skills/opencode-optimizer
cp SKILL.md ~/.agents/skills/opencode-optimizer/SKILL.md
```

For a project-local install:

```bash
mkdir -p .agents/skills/opencode-optimizer
cp SKILL.md .agents/skills/opencode-optimizer/SKILL.md
```

## Usage

Open your project with OpenCode and ask the agent to run the optimizer skill.

Example prompts:

```text
Use opencode-optimizer to review this project setup.
```

```text
Check which MCPs and skills should be disabled in this project config.
```

```text
Review my OpenCode config and suggest a project-level patch only.
```

```text
Run a full OpenCode project config optimization report.
```


## Custom command changes

When the skill suggests commands, it only reports project-local recommendations. If the user explicitly asks to add, create, write, or modify an OpenCode command, the agent must first read the official OpenCode Commands documentation:

```text
https://opencode.ai/docs/commands/
```

Command creation should follow the documented project-local formats, preferably `.opencode/commands/<name>.md` unless JSON config is explicitly requested. The skill should not guess command structure from memory, should check for collisions with existing or built-in commands, and should not create global commands unless explicitly requested.

## Read-only CLI checks

When available, the skill may use safe read-only OpenCode CLI commands such as:

```bash
opencode --version
opencode mcp list
opencode mcp auth list
opencode agent list
opencode auth list
opencode models <provider>
```

It does not run mutating commands such as:

```bash
opencode mcp add
opencode mcp auth
opencode mcp logout
opencode agent create
opencode plugin
opencode run
opencode upgrade
opencode uninstall
```

## Example output

```text
╔═══════════════════════════════════════════╗
║ opencode-optimizer report                 ║
╚═══════════════════════════════════════════╝

[Project type] Node library
[Confidence] Medium

設定健康度
- 無重大問題

MCP 實際載入狀態
- context7 │ connected │ B │ 保留 │ evidence: cli, config
- easy-mysql-mcp │ disabled │ 無需調整 │ evidence: cli
- brave-search │ connected │ C │ 建議屏蔽 │ confidence: Medium │ evidence: cli, absence

Patch 建議
新增 / 修改：
- mcp.brave-search.enabled = false
- permission.external_directory["/tmp/opencode/**"] = "allow"
- watcher.ignore += ["node_modules/**", "dist/**", ".git/**"]

可考慮：
- 設定 small_model 以降低輕量任務成本
```

## Safety model

This skill is advisory by default.

It will not:

- read or modify `~/.config/opencode/opencode.jsonc`
- write project config automatically
- expose secrets in reports
- run login, logout, upgrade, uninstall, or project-mutating OpenCode commands
- generate broad permission allows such as `"*": "allow"` without warning

It will:

- use `opencode mcp list` instead of reading `~/.config/opencode/opencode.jsonc`
- prefer project-level patches
- redact secrets from MCP command output
- mark uncertain findings as low confidence
- avoid producing high-risk patches when config health is invalid

## Recommended workflow

1. Run the skill in a project.
2. Review the patch summary.
3. Ask for a full `opencode.jsonc` only if the patch looks correct.
4. Apply the patch manually or ask the agent to generate the file.
5. Re-run `opencode mcp list` to confirm the loaded MCP state.

## Non-goals

This skill is not a runtime context optimizer.

It does not replace tools for:

- session context pruning
- lossless context management
- AGENTS.md deep cleanup
- tool output compression
- usage analytics
- agent memory design

Its job is narrower: make visible OpenCode project configuration cleaner, safer, and less noisy.

## License

Choose a license that matches your repository. MIT is a good default for small utility skills.
