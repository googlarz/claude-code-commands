# Claude Code Slash Commands

Complete reference of all `/` commands available in Claude Code, extracted directly from the v2.1.87 binary.

> Not all commands are visible to every user — availability depends on platform, plan, and environment. See [Visibility Rules](#visibility-rules).

---

## Built-in Commands

| Command | Aliases | Description | Args |
|---------|---------|-------------|------|
| `/add-dir` | | Add a new working directory | `<path>` |
| `/advisor` | | Configure the advisor model | `[<model>\|off]` |
| `/agents` | | Manage agent configurations | |
| `/branch` | `/fork` | Create a branch of the current conversation | `[name]` |
| `/brief` | | Toggle brief-only mode | |
| `/btw` | | Ask a quick side question without interrupting the main conversation | `<question>` |
| `/chrome` | | Claude in Chrome (Beta) settings | |
| `/clear` | `/reset`, `/new` | Clear conversation history and free up context | |
| `/color` | | Set the prompt bar color for this session | `<color\|default>` |
| `/commit` | | Create a git commit | |
| `/commit-push-pr` | | Commit, push, and open a PR | |
| `/compact` | | Clear conversation history but keep a summary in context | `[summarization instructions]` |
| `/config` | `/settings` | Open config panel | |
| `/context` | | Visualize current context usage as a colored grid | |
| `/copy` | | Copy Claude's last response to clipboard | `[N]` |
| `/cost` | | Show the total cost and duration of the current session | |
| `/debug` | | Enable debug logging for this session and help diagnose issues | `[issue description]` |
| `/desktop` | `/app` | Continue the current session in Claude Desktop | |
| `/diff` | | View uncommitted changes and per-turn diffs | |
| `/doctor` | | Diagnose and verify your Claude Code installation and settings | |
| `/effort` | | Set effort level for model usage | `[low\|medium\|high\|max\|auto]` |
| `/exit` | `/quit` | Exit the REPL | |
| `/export` | | Export the current conversation to a file or clipboard | `[filename]` |
| `/extra-usage` | | Configure extra usage to keep working when limits are hit | |
| `/fast` | | Toggle fast mode (claude.ai / console only) | `[on\|off]` |
| `/feedback` | | Submit feedback about Claude Code | `[report]` |
| `/help` | | Show help and available commands | |
| `/hooks` | | View hook configurations for tool events | |
| `/ide` | | Manage IDE integrations and show status | `[open]` |
| `/init` | | Initialize a new CLAUDE.md file with codebase documentation | |
| `/init-verifiers` | | Create verifier skill(s) for automated verification of code changes | |
| `/insights` | | Generate a report analyzing your Claude Code sessions | |
| `/install` | | Install Claude Code native build | `[options]` |
| `/install-github-app` | | Set up Claude GitHub Actions for a repository | |
| `/install-slack-app` | | Install the Claude Slack app | |
| `/keybindings` | | Open or create your keybindings configuration file | |
| `/login` | | Sign in with your Anthropic account | |
| `/logout` | | Sign out from your Anthropic account | |
| `/loop` | | Run a prompt or slash command on a recurring interval | `[interval] <prompt>` |
| `/mcp` | | Manage MCP servers | `[enable\|disable [server-name]]` |
| `/memory` | | Edit Claude memory files | |
| `/mobile` | `/ios`, `/android` | Show QR code to download the Claude mobile app | |
| `/model` | | Set the AI model (shows current model in description) | `[model]` |
| `/passes` | | Share a free week of Claude Code with friends | |
| `/permissions` | `/allowed-tools` | Manage allow & deny tool permission rules | |
| `/plan` | | Enable plan mode or view the current session plan | `[open\|<description>]` |
| `/plugin` | `/plugins`, `/marketplace` | Manage Claude Code plugins | |
| `/pr-comments` | | Get comments from a GitHub pull request | |
| `/privacy-settings` | | View and update your privacy settings | |
| `/rate-limit-options` | | Show options when rate limit is reached | |
| `/reload-plugins` | | Activate pending plugin changes in the current session | |
| `/release-notes` | | View release notes | |
| `/remote-control` | `/rc` | Connect this terminal for remote-control sessions | `[name]` |
| `/remote-env` | | Configure the default remote environment for teleport sessions | |
| `/rename` | | Rename the current conversation | `[name]` |
| `/resume` | `/continue` | Resume a previous conversation | `[id or search term]` |
| `/review` | | Review a pull request | |
| `/rewind` | `/checkpoint` | Restore the code and/or conversation to a previous point | |
| `/sandbox` | | Configure sandboxing (description reflects current sandbox state) | |
| `/schedule` | | Create, update, list, or run scheduled remote agents on a cron schedule | |
| `/security-review` | | Complete a security review of the pending changes on the current branch | |
| `/session` | `/remote` | Show remote session URL and QR code | |
| `/skills` | | List available skills | |
| `/stats` | | Show your Claude Code usage statistics and activity | |
| `/status` | | Show Claude Code status (version, model, account, API connectivity) | |
| `/statusline` | | Set up Claude Code's status line UI | |
| `/stickers` | | Order Claude Code stickers | |
| `/tag` | | Toggle a searchable tag on the current session | `<tag-name>` |
| `/tasks` | `/bashes` | List and manage background tasks | |
| `/terminal-setup` | | Install Shift+Enter / Option+Enter key bindings | |
| `/theme` | | Change the theme | |
| `/think-back` | | Your 2025 Claude Code Year in Review | |
| `/ultraplan` | | Claude Code on the web drafts an advanced plan you can edit and approve | `<prompt>` |
| `/upgrade` | | Upgrade to Max for higher rate limits and more Opus | |
| `/usage` | | Show plan usage limits | |
| `/version` | | Print the version this session is running | |
| `/vim` | | Toggle between Vim and Normal editing modes | |
| `/voice` | | Toggle voice mode | |
| `/web-setup` | | Set up Claude Code on the web (requires connecting your GitHub account) | |

---

## Bundled Skills

These ship with Claude Code as built-in skills and appear alongside built-in commands when you type `/`.

| Command | Description |
|---------|-------------|
| `/batch <instruction>` | Research and plan a large-scale change, then execute it in parallel across 5–30 isolated worktrees. Each agent runs tests and opens a PR. Requires a git repo. |
| `/claude-api` | Load Claude API and Agent SDK reference for your project's language. Also auto-activates when your code imports `anthropic` / `@anthropic-ai/sdk`. |
| `/debug [description]` | Enable debug logging and analyze the session debug log. |
| `/loop [interval] <prompt>` | Run a prompt or slash command on a recurring interval (e.g. `/loop 5m /foo`, defaults to 10m). |
| `/simplify [focus]` | Review recently changed files for reuse, quality, and efficiency issues, then fix them. Spawns three review agents in parallel. |

---

## Hidden / Dev-Only Commands

These exist in the binary but are not shown in `/help`.

| Command | Description |
|---------|-------------|
| `/heapdump` | Dump the JS heap to ~/Desktop |
| `/output-style` | Deprecated — use `/config` to change output style |
| `/thinkback-play` | Play the thinkback animation |

---

## Disabled Commands

Registered in the binary but `isEnabled: false` in v2.1.87.

| Command | Description |
|---------|-------------|
| `/ultraplan` | ~10–30 min · Claude Code on the web drafts an advanced plan you can edit and approve |

---

## Custom Skills

Any skill file becomes a slash command:

| Location | Scope |
|----------|-------|
| `~/.claude/skills/<name>/SKILL.md` | Personal (all projects) |
| `.claude/skills/<name>/SKILL.md` | Project-local |
| Plugin-provided | Plugin scope |
| Enterprise-provisioned | Enterprise scope |

A skill at `.claude/skills/explain-code/SKILL.md` becomes `/explain-code`.

---

## MCP Server Prompts

MCP servers can expose prompts as commands:

```
/mcp__<server-name>__<prompt-name>
```

Run `/mcp` to see connected servers and their available prompts.

---

## Visibility Rules

| Condition | Affected Commands |
|-----------|-------------------|
| macOS / Windows only | `/desktop` |
| Pro / Max plan only | `/upgrade`, `/privacy-settings`, `/extra-usage`, `/passes` |
| Terminal lacks native keybinding support | `/terminal-setup` (hidden otherwise) |
| claude.ai or console environment only | `/fast` |
| Remote-control feature enabled | `/session` |
| Account eligible for passes | `/passes` |

---

## All Aliases

| Alias | Resolves to |
|-------|-------------|
| `/reset`, `/new` | `/clear` |
| `/continue` | `/resume` |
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

**Version:** Claude Code v2.1.87
**Extracted:** 2026-04-04
**Method:** Binary analysis of `/Applications/Claude.app` + `claude-code/2.1.87` macOS build
