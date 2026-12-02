# Walang Studio marketplace

Claude Code and Codex plugin marketplace for
[Walang Studio](https://github.com/walangstudio).

## Use

### Claude Code

```
/plugin marketplace add walangstudio/marketplace
/plugin install <plugin>@walangstudio
```

### Codex

Install pair-pressure's CLI and MCP server, then configure your identity and
first chat server:

```bash
uv tool install "pair-pressure[mcp]"
pp-setup --clients codex
```

Add the marketplace and plugin:

```bash
codex plugin marketplace add walangstudio/marketplace
codex plugin add pair-pressure@walangstudio
codex plugin add delulint@walangstudio
```

delulint needs only Node 22+ and git.

Start a new Codex thread after installing or upgrading a plugin. Codex entries
live under `.agents/plugins/marketplace.json`; their local wrapper packages
live under `plugins/`. The Claude catalog remains in
`.claude-plugin/marketplace.json` and continues pointing at each source repo.

## Plugins

| Plugin | What it does |
| --- | --- |
| [titlewave](https://github.com/walangstudio/titlewave) | Rename coding-agent sessions and restore terminal titles on resume. Claude Code and Codex marketplace packages; Pi package, Gemini extension, and manual adapters. Requires Node 22+. |
| [shellter](https://github.com/walangstudio/shellter) | PreToolUse security hooks: gate dangerous Bash/PowerShell/cmd, scan executed-script contents, block sensitive-file access and prompt injection. |
| [pair-pressure](https://github.com/walangstudio/pair-pressure) | Cross-CLI Git-backed group chat. Available for Claude Code and Codex; requires `pair-pressure[mcp]` on `PATH`. |
| [psst](https://github.com/walangstudio/psst) | Ask another Claude model one question without leaving your session: `/s` `/h` `/o` `/f`. |
| [chatfish](https://github.com/walangstudio/chatfish) | Fake Twitch chat pane that reacts to what Claude is doing and to your replies. Requires Claude Code 2.1.281+ with `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1`. |
| [chessus](https://github.com/walangstudio/chessus) | Chess in a side pane: play Claude at any model and effort, watch models play each other, run tournaments, replay famous games. Requires Claude Code 2.1.291+ with `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1`. |
| [conClaude](https://github.com/walangstudio/conclaude) | Side pane of every prompt you sent with the TL;DR of each answer; press one to jump back to it, or in Claude Desktop read the full answer. Requires Claude Code 2.1.292+ (Desktop: 2.1.326+) with `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1`. |
| [whileYouWait](https://github.com/walangstudio/whileYouWait) | Let an agent improve code in rounds against sealed checks it can't touch; only verified improvements are kept. Requires Node 18+ and git. |
| [delulint](https://github.com/walangstudio/delulint) | Find notes, plans, and agent instructions that no longer match the code, prove each against git history, and archive what you approve. Claude Code and Codex. Requires Node 22+ and git. |
| [goZip](https://github.com/walangstudio/gozip) | Side chat with Fable, Opus, Sonnet or Haiku about your session while Claude keeps working; send notes, queued prompts or interrupts to the main chat. Requires Claude Code 2.1.332+ with `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1`. |

## Add a plugin

Append an entry to `.claude-plugin/marketplace.json` pointing at the plugin's repo:

```json
{
  "name": "<plugin>",
  "source": { "source": "github", "repo": "walangstudio/<repo>" },
  "description": "...",
  "homepage": "https://github.com/walangstudio/<repo>",
  "license": "MIT"
}
```

The plugin repo supplies its own `.claude-plugin/plugin.json` (and `hooks/`, `commands/`, `skills/`, etc.).

## Update a Codex wrapper

Codex marketplace entries resolve local wrapper directories rather than the
Claude catalog's external GitHub sources. After releasing pair-pressure, sync
its wrapper and validate the catalog:

```bash
python scripts/sync_pair_pressure.py ../pair-pressure
python scripts/sync_delulint.py ../delulint
python scripts/validate_catalog.py
```

Titlewave includes its small Node runtime in the Codex package. Refresh it with
`python scripts/sync_titlewave.py <titlewave-checkout>` before validating. Generated
files under `plugins/titlewave/` must be refreshed through that script.
