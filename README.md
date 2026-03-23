# harness-architect

A Claude Code skill that designs and scaffolds AI agent harnesses for any domain, using the 12-mechanism pattern library from [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code).

## The core idea

> **The model IS the agent. Your code is the harness.**

Building an AI agent doesn't mean writing intelligent code. It means building the *environment* the model operates in: tools it can invoke, knowledge it can load, context it can manage, permissions that keep it safe. The model does the reasoning. You build the vehicle.

This skill turns that philosophy into working Python code — for any domain.

## What it does

When you invoke `/harness-architect`, it:

1. **Interviews you** about your domain, tools needed, scale, and session length
2. **Selects mechanisms** from the 12-session pattern library (only what you actually need)
3. **Designs the harness** — tool inventory, context budget, safety boundaries, team topology
4. **Scaffolds `agent.py`** — a working Python agent pulled from the reference implementations
5. **Validates and explains** the output with run instructions

## The 12 mechanisms

The skill draws from the progressive pattern library in [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code):

| # | Mechanism | When to include |
|---|-----------|----------------|
| s01 | Agent loop | Always — the core `while stop_reason == "tool_use"` |
| s02 | Tool dispatch map | Always — `{name: handler}` registry, no if-else chains |
| s03 | TodoWrite planning | Multi-step tasks that lose coherence without a plan |
| s04 | Subagents | Exploratory subtasks that would pollute the main context |
| s05 | On-demand skill loading | Domain expertise injected via `tool_result`, not system prompt |
| s06 | Context compression | Sessions > 30 turns or infinite loops |
| s07 | File-based task graph | Goals that persist across restarts with dependencies |
| s08 | Background tasks | I/O-bound or slow shell operations (daemon threads + queue) |
| s09 | Agent teams | Tasks too large for one agent (JSONL mailboxes) |
| s10 | Team protocols | Shutdown handshakes, plan approval FSM |
| s11 | Autonomous task claiming | Self-organizing teams — no central coordinator |
| s12 | Worktree isolation | Parallel agents working in the same git repo |

## Installation

### Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI)
- [gstack](https://github.com/garrytan/gstack) installed at `~/.claude/skills/gstack/`

### Install the skill

```sh
# Clone this repo into your gstack skills directory
git clone https://github.com/louiswang524/harness-architect \
  ~/.claude/skills/gstack/harness-architect
```

That's it. Claude Code auto-discovers skills in `~/.claude/skills/gstack/`.

### Verify

Open Claude Code and run:

```
/harness-architect
```

You should see the skill activate and ask about your domain.

## Usage

### Basic

```
/harness-architect I want an agent that monitors a folder for new CSV files and generates markdown summary reports
```

### With more context

```
/harness-architect
  Domain: customer support
  Task: triage incoming tickets, assign priority, draft responses
  Tools: read ticket DB, write response drafts, send Slack notifications
  Scale: single agent, short interactive sessions
```

### Learn about a specific mechanism

```
/harness-architect explain how context compression (s06) works
```

```
/harness-architect when should I use subagents vs background tasks?
```

## Example output

Given the prompt `"an agent that watches a data directory and auto-generates reports"`, the skill produces:

**Mechanism selection:**

| Mechanism | Included | Reason |
|-----------|----------|--------|
| s01 Agent loop | Yes | Foundation |
| s02 Tool dispatch | Yes | Foundation |
| s07 Task graph | Yes | Track which files are processed |
| s08 Background tasks | Yes | File processing is I/O-bound |

**Generated files:**
```
agent.py          # Runnable agent with watch_dir, process_csv, write_report tools
requirements.txt  # anthropic>=0.25.0, python-dotenv>=1.0.0
.env.example      # ANTHROPIC_API_KEY, MODEL_ID
```

**Run it:**
```sh
cp .env.example .env   # add your ANTHROPIC_API_KEY
pip install -r requirements.txt
python agent.py
```

## How the scaffold is generated

The skill clones the [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) reference implementations to `~/.gstack/learn-claude-code/` and reads the exact session files matching your selected mechanisms. It then assembles a minimal `agent.py` from those patterns — no bloat, no unused mechanisms.

**Scaffold rules enforced:**
- `TOOL_HANDLERS = {name: fn}` dispatch (never nested if-else)
- `safe_path()` guards all file operations against workspace escapes
- Dangerous command blocklist (`rm -rf /`, `sudo`, etc.) in every bash handler
- All subprocess calls have `timeout=120`
- All tool outputs capped at 50,000 chars to prevent context explosion
- `ANTHROPIC_API_KEY` and `MODEL_ID` always loaded from `.env`

## Multi-provider support

The generated `.env.example` includes configuration for Anthropic-compatible providers:

| Provider | MODEL_ID |
|----------|----------|
| Anthropic (default) | `claude-sonnet-4-6` |
| MiniMax | `MiniMax-M2.5` |
| GLM (Zhipu) | `glm-5` |
| Kimi (Moonshot) | `kimi-k2.5` |
| DeepSeek | `deepseek-chat` |

## Source

Pattern library: [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)

Skill standard: [SKILL.md](./SKILL.md) — compatible with Claude Code, Cursor, Codex, and Gemini CLI.

## License

MIT
