# Claude Code Slash Commands — Complete Reference

Complete reference of **every** `/` command in Claude Code as of v2.1.92 (April 2026). Extracted from the macOS native binary via `strings` + regex on the embedded JS bundle, then reconciled with the [official changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) through v2.1.92.

> Not all commands are visible to every user — availability depends on platform, plan, environment, and feature flags. See [Visibility Rules](#visibility-rules) and [Enablement Conditions](#enablement-conditions).

---

## Table of Contents

- [Built-in Commands](#built-in-commands)
- [Bundled Skills](#bundled-skills)
- [Hidden / Dev-Only Commands](#hidden--dev-only-commands)
- [Disabled Commands](#disabled-commands)
- [Removed Commands](#removed-commands-post-v2187)
- [Internals](#internals)
  - [Command Types](#command-types)
  - [Availability Constraints](#availability-constraints)
  - [Enablement Conditions](#enablement-conditions)
  - [Visibility Rules](#visibility-rules)
- [Extensibility](#extensibility)
  - [Custom Skills](#custom-skills)
  - [MCP Server Prompts](#mcp-server-prompts)
- [All Aliases](#all-aliases)
- [Version History](#version-history)
- [Methodology](#methodology)

---

## Built-in Commands

### Session & Conversation

| Command | Aliases | Description | Args |
|---------|---------|-------------|------|
| `/clear` | `/reset`, `/new` | Clear conversation history and free up context | |
| `/compact` | | Clear conversation history but keep a summary in context | `[summarization instructions]` |
| `/branch` | `/fork` | Create a branch of the current conversation at this point | `[name]` |
| `/resume` | `/continue` | Resume a previous conversation | `[id or search term]` |
| `/rewind` | `/checkpoint` | Restore the code and/or conversation to a previous point | |
| `/rename` | | Rename the current conversation | `[name]` |
| `/export` | | Export the current conversation to a file or clipboard | `[filename]` |
| `/exit` | `/quit` | Exit the REPL | |
| `/btw` | | Ask a quick side question without interrupting the main conversation | `<question>` |

### Model & Performance

| Command | Aliases | Description | Args |
|---------|---------|-------------|------|
| `/model` | | Set the AI model for Claude Code (shows current model in description) | `[model]` |
| `/effort` | | Set effort level for model usage | `[low\|medium\|high\|max\|auto]` |
| `/fast` | | Toggle fast mode (same model, faster output) | `[on\|off]` |
| `/advisor` | | Configure the advisor model | `[<model>\|off]` |
| `/brief` | | Toggle brief-only mode | |

### Configuration & Settings

| Command | Aliases | Description | Args |
|---------|---------|-------------|------|
| `/config` | `/settings` | Open config panel | |
| `/theme` | | Change the theme | |
| `/color` | | Set the prompt bar color for this session | `<color\|default>` |
| `/keybindings` | | Open or create your keybindings configuration file | |
| `/terminal-setup` | | Install Shift+Enter / Option+Enter key bindings for newlines | |
| `/statusline` | | Set up Claude Code's status line UI | |
| `/permissions` | `/allowed-tools` | Manage allow & deny tool permission rules | |
| `/sandbox` | | Configure sandboxing (description dynamically reflects current state) | |
| `/memory` | | Edit Claude memory files | |
| `/hooks` | | View hook configurations for tool events | |
| `/privacy-settings` | | View and update your privacy settings | |

### Code & Git

| Command | Aliases | Description | Args |
|---------|---------|-------------|------|
| `/commit` | | Create a git commit | |
| `/commit-push-pr` | | Commit, push, and open a PR | |
| `/diff` | | View uncommitted changes and per-turn diffs | |
| `/pr-comments` | | Get comments from a GitHub pull request | |
| `/security-review` | | Complete a security review of the pending changes on the current branch | |

### Planning & Tasks

| Command | Aliases | Description | Args |
|---------|---------|-------------|------|
| `/plan` | | Enable plan mode or view the current session plan | `[open\|<description>]` |
| `/ultraplan` | | ~10–30 min · Claude Code on the web drafts an advanced plan you can edit and approve | `<prompt>` |
| `/ultrareview` | | ~10–20 min · Finds and verifies bugs in your branch. Runs in Claude Code on the web | |
| `/tasks` | `/bashes` | List and manage background tasks | |
| `/schedule` | | Create, update, list, or run scheduled remote agents on a cron schedule | |

### Diagnostics & Info

| Command | Aliases | Description | Args |
|---------|---------|-------------|------|
| `/help` | | Show help and available commands | |
| `/status` | | Show Claude Code status (version, model, account, API connectivity, tool statuses) | |
| `/doctor` | | Diagnose and verify your Claude Code installation and settings | |
| `/context` | | Visualize current context usage as a colored grid | |
| `/cost` | | Show the total cost and duration of the current session | |
| `/usage` | | Show plan usage limits | |
| `/stats` | | Show your Claude Code usage statistics and activity | |
| `/insights` | | Generate a report analyzing your Claude Code sessions | |
| `/version` | | Print the version this session is running (not what autoupdate downloaded) | |
| `/release-notes` | | View release notes | |
| `/debug` | | Enable debug logging for this session and help diagnose issues | `[issue description]` |
| `/copy` | | Copy Claude's last response to clipboard | `[N]` |
| `/powerup` | | Interactive lessons teaching Claude Code features with animated demos | |

### Integrations & Plugins

| Command | Aliases | Description | Args |
|---------|---------|-------------|------|
| `/mcp` | | Manage MCP servers | `[enable\|disable [server-name]]` |
| `/plugin` | `/plugins`, `/marketplace` | Manage Claude Code plugins | |
| `/reload-plugins` | | Activate pending plugin changes in the current session | |
| `/skills` | | List available skills | |
| `/ide` | | Manage IDE integrations and show status | `[open]` |
| `/chrome` | | Claude in Chrome (Beta) settings | |
| `/install-github-app` | | Set up Claude GitHub Actions for a repository | |
| `/install-slack-app` | | Install the Claude Slack app | |
| `/init` | | Initialize a new CLAUDE.md file with codebase documentation | |
| `/init-verifiers` | | Create verifier skill(s) for automated verification of code changes | |
| `/add-dir` | | Add a new working directory | `<path>` |

### Account & Platform

| Command | Aliases | Description | Args |
|---------|---------|-------------|------|
| `/login` | | Sign in with your Anthropic account (or switch accounts if already signed in) | |
| `/logout` | | Sign out from your Anthropic account | |
| `/upgrade` | | Upgrade to Max for higher rate limits and more Opus | |
| `/extra-usage` | | Configure extra usage to keep working when limits are hit | |
| `/passes` | | Share a free week of Claude Code with friends and earn extra usage | |
| `/rate-limit-options` | | Show options when rate limit is reached | |
| `/feedback` | `/bug` | Submit feedback about Claude Code | `[report]` |
| `/stickers` | | Order Claude Code stickers | |

### Remote & Cloud

| Command | Aliases | Description | Args |
|---------|---------|-------------|------|
| `/remote-control` | `/rc` | Connect this terminal for remote-control sessions | `[name]` |
| `/remote-env` | | Configure the default remote environment for teleport sessions | |
| `/session` | `/remote` | Show remote session URL and QR code | |
| `/desktop` | `/app` | Continue the current session in Claude Desktop | |
| `/mobile` | `/ios`, `/android` | Show QR code to download the Claude mobile app | |
| `/web-setup` | | Set up Claude Code on the web (requires connecting your GitHub account) | |
| `/voice` | | Toggle voice mode | |
| `/install` | | Install Claude Code native build | `[options]` |

### Seasonal / Promo

| Command | Description |
|---------|-------------|
| `/think-back` | Your 2025 Claude Code Year in Review |

---

## Bundled Skills

These ship with Claude Code as built-in skills (`userInvocable: true`) and appear alongside built-in commands when you type `/`. They run as prompt-based workflows, not native UI.

| Command | Args | Description | Added |
|---------|------|-------------|-------|
| `/batch` | `<instruction>` | Research and plan a large-scale change, then execute it in parallel across 5–30 isolated worktree agents. Each agent runs tests and opens a PR. Requires a git repo. | v2.1.63 |
| `/claude-api` | | Load Claude API and Agent SDK reference for your project's language (Python, TS, Java, Go, Ruby, C#, PHP, cURL). Auto-activates when code imports `anthropic` / `@anthropic-ai/sdk` / `claude_agent_sdk`. | v2.1.69 |
| `/debug` | `[description]` | Enable debug logging and analyze the session debug log. | |
| `/loop` | `[interval] <prompt>` | Run a prompt or slash command on a recurring interval (e.g. `/loop 5m /foo`, defaults to 10m). Useful for polling deployments or babysitting PRs. | v2.1.71 |
| `/schedule` | `[description]` | Create, update, list, or run scheduled remote agents (triggers) that execute on a cron schedule. | |
| `/simplify` | `[focus]` | Review recently changed files for reuse, quality, and efficiency issues, then fix them. Spawns three review agents in parallel. Pass text to focus on specific concerns. | v2.1.63 |

### Non-User-Invocable Skills

These skills exist but are only triggered automatically by Claude, not via `/` commands:

| Skill | Description |
|-------|-------------|
| `keybindings-help` | Auto-triggered when user asks about keyboard shortcuts, rebinding keys, or chord bindings |

---

## Hidden / Dev-Only Commands

These exist in the binary but are marked `isHidden: true` and do not appear in `/help`. They may be removed without notice.

| Command | Description | Notes |
|---------|-------------|-------|
| `/heapdump` | Dump the JS heap to ~/Desktop | Dev debugging / memory diagnostics |
| `/thinkback-play` | Play the thinkback animation | Companion to `/think-back` |
| `/bridge-kick` | Inject bridge failure states for manual recovery testing | Internal dev/QA tool |

---

## Disabled / Feature-Flagged Commands

Registered in the binary but gated behind feature flags or `isEnabled: () => false`. May be enabled in specific environments or future versions.

| Command | Description | Condition |
|---------|-------------|-----------|
| `/ultraplan` | ~10–30 min · Claude Code on the web drafts an advanced plan you can edit and approve | Requires web account + GitHub repo; gated behind feature flag |
| `/ultrareview` | ~10–20 min · Finds and verifies bugs in your branch. Runs on the web | Gated behind feature flag |
| `/version` | Print the version this session is running (not what autoupdate downloaded) | `isEnabled: !1` — present but disabled |

---

## Removed / Deprecated Commands

Commands that were once available but have been removed or deprecated. Included for completeness.

| Command | Status | Version | Replacement | Original Description |
|---------|--------|---------|-------------|---------------------|
| `/tag` | **Removed** | v2.1.92 | None | Toggle a searchable tag on the current session |
| `/vim` | **Removed** | v2.1.92 | `/config` → Editor mode | Toggle between Vim and Normal editing modes |
| `/output-style` | **Deprecated** | v2.1.73 | `/config` | Change output style (still in binary as hidden) |
| `/review` | **Deprecated** | — | Install `code-review` plugin | Review a pull request (moved to plugin) |

---

## Internals

### Command Types

Every command is registered with a `type` that determines how it renders and executes:

| Type | Behavior | Examples |
|------|----------|----------|
| `local-jsx` | Renders a React (JSX) component in the terminal UI | `/config`, `/model`, `/theme`, `/agents` |
| `local` | Executes a plain function, no JSX UI | `/clear`, `/compact`, `/cost`, `/vim` |
| `prompt` | Injects a system prompt and delegates to the LLM | `/commit`, `/init`, `/review`, `/insights` |
| `skill` | Runs a `SKILL.md`-based workflow with optional subagents | `/batch`, `/simplify`, `/loop` |

### Availability Constraints

Some commands are restricted to specific Claude Code environments:

| Environment | Commands |
|-------------|----------|
| `claude-ai` only | `/chrome`, `/desktop`, `/install-slack-app`, `/upgrade`, `/usage`, `/voice`, `/web-setup` |
| `claude-ai` + `console` | `/fast`, `/install-github-app` |
| All environments | Everything else |

### Enablement Conditions

Commands can be dynamically disabled based on environment variables, feature flags, or account state:

| Command | Condition |
|---------|-----------|
| `/login` | Disabled if `DISABLE_LOGIN_COMMAND` env var set |
| `/logout` | Disabled if `DISABLE_LOGOUT_COMMAND` env var set |
| `/doctor` | Disabled if `DISABLE_DOCTOR_COMMAND` env var set |
| `/compact` | Disabled if `DISABLE_COMPACT` env var set |
| `/feedback` | Disabled if `DISABLE_FEEDBACK_COMMAND` env var set, or on Bedrock / Vertex |
| `/extra-usage` | Disabled if `DISABLE_EXTRA_USAGE_COMMAND` env var set |
| `/install-github-app` | Disabled if `DISABLE_INSTALL_GITHUB_APP_COMMAND` env var set |
| `/upgrade` | Disabled if `DISABLE_UPGRADE_COMMAND` env var set or enterprise plan |
| `/fast` | Requires fast mode capability in current environment |
| `/voice` | Requires voice capability in current environment |
| `/keybindings` | Requires shell integration support |
| `/brief` | Gated behind `enable_slash_command` feature flag |
| `/think-back` | Gated behind `tengu_thinkback` feature flag |
| `/web-setup` | Gated behind `tengu_cobalt_lantern` feature flag |
| `/remote-env` | Requires remote sessions feature + `allow_remote_sessions` flag |
| `/session` | Requires remote session to be active |
| `/extra-usage` | Requires extra-usage support in current environment |
| `/privacy-settings` | Pro/Max plan required |
| `/rate-limit-options` | Only appears when rate-limited |
| `/init` | `CLAUDE_CODE_NEW_INIT=1` enables interactive setup flow |

### Experimental Feature Flags

| Env Var | Effect |
|---------|--------|
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` | Enables agent teams feature |
| `CLAUDE_CODE_NEW_INIT=1` | Makes `/init` run an interactive setup flow instead of default |

### Visibility Rules

Commands can be hidden from the `/help` list even when enabled:

| Condition | Affected Commands |
|-----------|-------------------|
| macOS / Windows only | `/desktop` |
| Pro / Max plan only | `/upgrade`, `/privacy-settings`, `/extra-usage` |
| Terminal natively supports keybindings | `/terminal-setup` is hidden |
| `claude.ai` or `console` environment only | `/fast` |
| Remote-control feature active | `/session` visible |
| Account eligible for passes + has cache | `/passes` visible |
| Always hidden (dev tools) | `/heapdump`, `/output-style`, `/thinkback-play`, `/bridge-kick` |

---

## Extensibility

### Custom Skills

Any `SKILL.md` file at these locations becomes a slash command:

| Location | Scope |
|----------|-------|
| `~/.claude/skills/<name>/SKILL.md` | Personal (all projects) |
| `.claude/skills/<name>/SKILL.md` | Project-local |
| Plugin-provided | Plugin scope |
| Enterprise-provisioned | Enterprise scope |

A skill at `.claude/skills/explain-code/SKILL.md` becomes `/explain-code`.

**Skill frontmatter fields:** `name`, `description`, `disable-model-invocation`, `allowed-tools`, `effort`, `context`, and more. See [official skill docs](https://code.claude.com/docs/en/slash-commands).

### MCP Server Prompts

MCP servers can expose prompts that appear as commands:

```
/mcp__<server-name>__<prompt-name>
```

Run `/mcp` to see connected servers and their available prompts.

---

## All Aliases

| Alias | Resolves to |
|-------|-------------|
| `/reset`, `/new` | `/clear` |
| `/continue` | `/resume` |
| `/bug` | `/feedback` |
| `/fork` | `/branch` |
| `/checkpoint` | `/rewind` |
| `/quit` | `/exit` |
| `/app` | `/desktop` |
| `/ios`, `/android` | `/mobile` |
| `/settings` | `/config` |
| `/allowed-tools` | `/permissions` |
| `/plugins`, `/marketplace` | `/plugin` |
| `/rc` | `/remote-control` |
| `/remote` | `/session` |
| `/bashes` | `/tasks` |

---

## Version History

Selected commands and the version they were introduced or changed:

| Version | Change |
|---------|--------|
| v2.1.59 | `/copy` interactive code block picker, `/memory` auto-memory management |
| v2.1.63 | `/batch` and `/simplify` bundled skills |
| v2.1.69 | `/claude-api` skill, `/reload-plugins` |
| v2.1.71 | `/loop` skill |
| v2.1.73 | `/output-style` deprecated (replaced by `/config`) |
| v2.1.75 | `/color` prompt bar color |
| v2.1.76 | `/effort` model effort level |
| v2.1.87 | Binary extraction baseline |
| v2.1.90 | `/powerup` interactive lessons added |
| v2.1.91 | MCP tool result persistence override, `disableSkillShellExecution` setting |
| v2.1.92 | `/tag` and `/vim` removed; `/cost` per-model breakdown; `/release-notes` interactive version picker; interactive Bedrock setup wizard |

---

## Methodology

This reference was generated by:

1. **Binary extraction** — running `strings` on the native Mach-O binary at `Claude.app/Contents/MacOS/claude` (the CLI JS bundle is embedded in this binary, not in `app.asar`)
2. **Regex matching** — finding all `type:"local-jsx"`, `type:"local"`, `type:"prompt"` registrations with their `name`, `description`, `aliases`, `argumentHint`, `isHidden`, `isEnabled`, and `availability` fields in the extracted strings
3. **Changelog cross-reference** — checking [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog) for version history
4. **Official docs verification** — confirming against [code.claude.com/docs/en/commands](https://code.claude.com/docs/en/commands) and [code.claude.com/docs/en/slash-commands](https://code.claude.com/docs/en/slash-commands)

---

**Reference version:** Claude Code v2.1.92 (latest as of 2026-04-04)
**Binary extracted from:** v2.1.87 (macOS arm64), reconciled with changelog through v2.1.92
**Total:** 76 active built-in commands + 6 bundled skills + 3 hidden + 3 disabled + 4 removed/deprecated = **92 commands documented**
