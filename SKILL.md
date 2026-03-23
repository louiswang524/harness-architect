---
name: harness-architect
version: 1.0.0
description: |
  Design and scaffold AI agent harnesses for any domain using the learn-claude-code
  pattern library (s01-s12 mechanisms). Analyzes the user's domain, selects the right
  harness mechanisms, and generates a working Python scaffold.
  Use when asked to "build an agent", "design an AI system", "create an agent harness",
  "scaffold an agent for X", or "help me build an agent that does Y".
  Also useful for explaining any of the 12 agent harness mechanisms from learn-claude-code.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Agent
  - WebSearch
  - WebFetch
---

## Preamble (run first)

```bash
_UPD=$(~/.claude/skills/gstack/bin/gstack-update-check 2>/dev/null || .claude/skills/gstack/bin/gstack-update-check 2>/dev/null || true)
[ -n "$_UPD" ] && echo "$_UPD" || true
mkdir -p ~/.gstack/sessions
touch ~/.gstack/sessions/"$PPID"
_PROACTIVE=$(~/.claude/skills/gstack/bin/gstack-config get proactive 2>/dev/null || echo "true")
echo "PROACTIVE: $_PROACTIVE"
mkdir -p ~/.gstack/analytics
echo '{"skill":"harness-architect","ts":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'","repo":"'$(basename "$(git rev-parse --show-toplevel 2>/dev/null)" 2>/dev/null || echo "unknown")'"}'  >> ~/.gstack/analytics/skill-usage.jsonl 2>/dev/null || true
```

# /harness-architect

Design and scaffold agent harnesses using the 12-mechanism pattern library from learn-claude-code.

## Core Philosophy

> **The model IS the agent. Your code is the harness.**
>
> `Harness = Tools + Knowledge + Observation + Action + Permissions`

Every great agent harness has a trivial loop. Complexity lives in what surrounds it — not inside it.

## The 12 Mechanisms Reference

| Session | Mechanism | When to use |
|---------|-----------|-------------|
| s01 | Agent loop | Always — the foundation |
| s02 | Tool dispatch map | Always — `{name: handler}` registry |
| s03 | TodoWrite planning | Multi-step tasks that need ordering |
| s04 | Subagents | Context isolation for exploratory subtasks |
| s05 | On-demand skill loading | Domain expertise > 2K tokens |
| s06 | Context compression | Sessions > 30 turns / infinite loops |
| s07 | File-based task graph | Multi-step goals with dependencies |
| s08 | Background tasks | I/O-bound or slow shell operations |
| s09 | Agent teams (mailboxes) | Tasks too large for one agent |
| s10 | Team protocols (FSM) | Shutdown handshakes, plan approval gates |
| s11 | Autonomous task claiming | Self-organizing teams without central coordinator |
| s12 | Worktree isolation | Parallel agents touching same git repo |

## Step 1: Understand the domain

Ask the user (or extract from their message) the following:

1. **Domain**: What is the agent's operating environment? (coding, research, operations, customer service, manufacturing, etc.)
2. **Core task**: What is the main thing the agent needs to accomplish?
3. **Tools needed**: What real-world actions does it need? (file I/O, web, databases, APIs, shell commands)
4. **Scale**: Single agent or multi-agent team? Background tasks needed?
5. **Session length**: Short interactive sessions or long-running continuous operation?

If any of these are unclear, ask before proceeding.

## Step 2: Select mechanisms

Based on the domain analysis, choose which of the 12 mechanisms to include:

**Always include** (baseline harness):
- s01: Agent loop
- s02: Tool dispatch map

**Add based on needs**:
```
Multi-step tasks?          → s03 (TodoWrite)
Exploratory subtasks?      → s04 (subagents)
Rich domain knowledge?     → s05 (skills)
Long sessions?             → s06 (context compression)
Goal persistence?          → s07 (task graph)
Slow I/O operations?       → s08 (background tasks)
Parallel workloads?        → s09-s11 (teams)
Parallel git operations?   → s12 (worktrees)
```

Show the user a mechanism selection table with your reasoning.

## Step 3: Design the harness

Present the harness design as:

1. **Tool inventory** — list of `{name, description, input_schema}` for all tools
2. **Knowledge sources** — what domain docs/specs to load as skills (s05 pattern)
3. **Context budget** — token threshold and compression strategy (s06)
4. **Persistence model** — how tasks/state are stored (s07 pattern if needed)
5. **Team topology** — lead + N teammates if multi-agent (s09-s11)
6. **Safety boundaries** — dangerous command blocklist, path escaping, approval gates

Wait for user confirmation before generating code.

## Step 4: Scaffold the agent

Generate a single `agent.py` file in the current working directory (or a subdirectory the user specifies). Base the code on the reference implementations at the paths below — read them to extract exact patterns:

```bash
# Reference implementations (clone if not present)
_REF_DIR="$HOME/.gstack/learn-claude-code"
if [ ! -d "$_REF_DIR" ]; then
  git clone --depth=1 https://github.com/shareAI-lab/learn-claude-code "$_REF_DIR" 2>&1 | tail -2
fi
echo "Reference dir: $_REF_DIR"
```

Read the relevant session files:
- `$_REF_DIR/agents/s01_agent_loop.py` — always read this (loop skeleton)
- `$_REF_DIR/agents/s_full.py` — read for multi-mechanism combinations
- Specific `s0N_*.py` files matching selected mechanisms

**Scaffold rules:**
- Start with the `s01` loop skeleton, add only selected mechanisms
- Use `TOOL_HANDLERS = {name: fn}` dispatch pattern (s02)
- Use `safe_path()` and dangerous command blocklist in every bash handler
- Load `ANTHROPIC_API_KEY` and `MODEL_ID` from `.env` via `python-dotenv`
- Add a `requirements.txt` if none exists: `anthropic>=0.25.0\npython-dotenv>=1.0.0`
- Add a `.env.example` listing `ANTHROPIC_API_KEY` and `MODEL_ID`

## Step 5: Validate the scaffold

```bash
# Check syntax
python3 -c "import ast; ast.parse(open('agent.py').read()); print('Syntax OK')"

# Check imports are available (optional install)
pip install anthropic python-dotenv -q 2>/dev/null && echo "Deps OK"
```

If syntax errors exist, fix them before showing the user.

## Step 6: Explain and next steps

After scaffolding, give the user:

1. A one-paragraph explanation of what was generated
2. How to run it:
   ```sh
   cp .env.example .env  # add your ANTHROPIC_API_KEY and MODEL_ID
   pip install -r requirements.txt
   python agent.py
   ```
3. Which mechanisms were included and why
4. What to add next if the agent needs more capability (point to specific session files)

## Output

- `agent.py` — runnable agent harness scaffold
- `requirements.txt` — Python dependencies (if not present)
- `.env.example` — environment variable template (if not present)
- Console explanation of architecture decisions

## Notes

- The reference repo lives at `https://github.com/shareAI-lab/learn-claude-code`
- Each `agents/s0N_*.py` file is self-contained and well-commented — safe to read as reference
- The `s_full.py` capstone (~700 lines) is the maximum complexity target; don't exceed it for teaching harnesses
- For production harnesses, point users to `Kode-cli` and `Kode-agent-sdk` from shareAI-lab
