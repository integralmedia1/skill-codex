# Codex CLI Integration for Claude Code

## Purpose
Enable Claude Code to invoke the Codex CLI (`codex exec` and session resumes) for automated code analysis, refactoring, code review, and editing workflows.

Fork of [skills-directory/skill-codex](https://github.com/skills-directory/skill-codex) with enhancements: updated models (gpt-5.4 default), new flags (`--add-dir`, `--ephemeral`, `-i` images, `codex exec review`), and `printf` for safe prompt piping.

## Prerequisites
- `codex` CLI installed and available on `PATH`.
- Codex configured with valid credentials and settings.
- Confirm the installation by running `codex --version`; resolve any errors before using the skill.

## Installation

This repository is structured as a [Claude Code Plugin](https://code.claude.com/docs/en/plugins) with a marketplace. You can install it as a **plugin** (recommended) or extract it as a **standalone skill**.

### Option 1: Plugin Installation (Recommended)

Install via Claude Code's plugin system for automatic updates:

```
/plugin marketplace add integralmedia1/skill-codex
/plugin install skill-codex@skill-codex
```

### Option 2: Standalone Skill Installation

Extract the skill folder manually:

```bash
git clone --depth 1 git@github.com:integralmedia1/skill-codex.git /tmp/skill-codex-temp && \
mkdir -p ~/.claude/skills && \
cp -r /tmp/skill-codex-temp/plugins/skill-codex/skills/codex ~/.claude/skills/codex && \
rm -rf /tmp/skill-codex-temp
```

## Usage

### Important: Thinking Tokens
By default, this skill suppresses thinking tokens (stderr output) using `2>/dev/null` to avoid bloating Claude Code's context window. If you want to see the thinking tokens for debugging or insight into Codex's reasoning process, explicitly ask Claude to show them.

### Example Workflow

**User prompt:**
```
Use codex to analyze this repository and suggest improvements.
```

**Claude Code response:**
Claude will activate the Codex skill and:
1. Ask which model to use (`gpt-5.4`, `gpt-5.3-codex-spark`, `gpt-5.3-codex`, or `gpt-5.2`) unless already specified in your prompt.
2. Ask which reasoning effort level (`low`, `medium`, `high`, or `xhigh`) unless already specified.
3. Select appropriate sandbox mode (defaults to `read-only` for analysis).
4. Run a command like:
```bash
codex exec -m gpt-5.4 \
  --config model_reasoning_effort="high" \
  --sandbox read-only \
  --skip-git-repo-check \
  "Analyze this repository comprehensively..." 2>/dev/null
```

**Result:**
Claude will summarize the Codex analysis output, highlighting key suggestions and asking if you'd like to continue with follow-up actions.

### Models

| Model | Best For |
|-------|----------|
| `gpt-5.4` | Default, strongest reasoning |
| `gpt-5.3-codex-spark` | Fast agentic coding |
| `gpt-5.3-codex` | Balanced agentic coding |
| `gpt-5.2` | General frontier model |

### Reasoning Effort

| Level | Best For |
|-------|----------|
| `high` | Default, deep analysis and quality output |
| `xhigh` | Maximum quality, longest thinking time |
| `medium` | Quick daily tasks |
| `low` | Fast, simple operations |

### Sandbox Modes

| Mode | Behavior |
|------|----------|
| `read-only` | No file modifications (default for analysis) |
| `workspace-write` | Can edit files in workspace |
| `danger-full-access` | Full network and filesystem access |

### Session Management

Codex sessions persist and can be resumed:

```bash
# Resume most recent session
printf '%s' "continue with..." | codex exec --skip-git-repo-check resume --last

# Resume interactively
codex resume --last

# Fork a previous session
codex fork --last
```

### Detailed Instructions
See [`plugins/skill-codex/skills/codex/SKILL.md`](plugins/skill-codex/skills/codex/SKILL.md) for complete operational instructions, CLI options, and workflow guidance.

## License

MIT License - see [LICENSE](LICENSE) for details.
