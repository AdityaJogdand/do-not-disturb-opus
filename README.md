<p>
  <img src="./.claude-plugin/icon.png" alt="A sleeping robot with a Do Not Disturb sign" width="240">
</p>

# Do Not Disturb Opus

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A Claude Code plugin that lets Sonnet do the everyday work and wakes Opus only when the problem deserves it.

Most prompts are small: a rename, a quick fix, a lookup. Some need real thought. Running Opus for all of them costs more than it has to, and switching models by hand is easy to forget. This plugin gives Claude a rule for when to ask for the bigger brain.

It's two subagents, one skill, one hook and plain text. Read them, change them, make them your own.

## Installation (30-second setup)

### 1. Get the plugin

<details>
<summary><strong>From GitHub</strong></summary>

```bash
claude plugin marketplace add AdityaJogdand/do-not-disturb-opus
claude plugin install do-not-disturb-opus@do-not-disturb-opus
```

To update:

```bash
claude plugin marketplace update do-not-disturb-opus
claude plugin update do-not-disturb-opus@do-not-disturb-opus
```

</details>

<details>
<summary><strong>Inside Claude Code</strong></summary>

```
/plugin marketplace add AdityaJogdand/do-not-disturb-opus
/plugin install do-not-disturb-opus@do-not-disturb-opus
```

</details>

<details>
<summary><strong>Local clone</strong> (editable files)</summary>

```bash
git clone https://github.com/AdityaJogdand/do-not-disturb-opus.git
claude plugin marketplace add ./do-not-disturb-opus
claude plugin install do-not-disturb-opus@do-not-disturb-opus
```

</details>

### 2. Set Sonnet as your main model

The plugin does not set the main model. Add `model` to `~/.claude/settings.json`:

```json
{ "model": "sonnet" }
```

Or start a single session with `claude --model sonnet`.

### 3. Restart Claude Code. Opus can go back to sleep.

You need Claude Code, access to Opus on your plan or API account, and a POSIX shell with `cat` (used by the hook).

## Use It

Just work as usual: Sonnet handles everyday tasks and wakes Opus for hard ones.

For extra help there is one command, `/do-not-disturb-opus:ask`. Say what you need in your own words, or type nothing for a menu.

```
/do-not-disturb-opus:ask is this login code safe?
/do-not-disturb-opus:ask which database should I use?
/do-not-disturb-opus:ask
```

## Patterns

You don't need to remember these names. The skill picks one from your words.

| Pattern | What happens | Cost | Asks first |
|---|---|---|---|
| Check | A checker grades the finished work, pass or fail | Low | No |
| Weak spots | The checker tries to break it: edge cases, security, failures | Low | No |
| Opinions | Opus, Sonnet and Haiku answer separately; you get where they agree, where they differ and a decision | High, about 3-4x (estimate) | Yes |
| Plan and build | Opus plans, Sonnet builds and tests, the checker compares the result with the plan | Medium | Yes |

Asking "check this" or "find weak spots" in plain English also works. After risky changes (auth, payments, data migrations, concurrency), Claude is told to offer a check.

<details>
<summary><strong>Examples</strong> (restyled excerpts from real test runs)</summary>

<p>
  <img src="./assets/1-menu.png" alt="The menu shown by the bare command" width="400">
  <img src="./assets/2-weak-spots.png" alt="The checker finding SQL injection in a login function" width="400">
  <img src="./assets/3-opinions.png" alt="Three models reaching one decision on a job queue" width="400">
  <img src="./assets/4-plan-and-build.png" alt="Plan and build creating a todo CLI" width="400">
</p>

</details>

## Why This Plugin Exists

### #1: Small Jobs Don't Need The Big Model

**The Problem**. If Opus is your main model, it handles every typo and every "run the tests".

**The Fix** is to keep Sonnet in the main session. Quick fixes, small edits, lookups, commands, summaries and conversation stay there, with no handoff.

### #2: Hard Problems Need More Thought

**The Problem**. Architecture, planning, hard debugging and design reviews are where you want the stronger model, and you may not remember to switch.

**The Fix** is [`deep-thinker`](./agents/deep-thinker.md), an Opus subagent. It can read, search and browse the web, but cannot edit files or run commands. Sonnet passes it only the relevant context (goal, constraints, key facts, file paths, errors), then checks the result and applies any changes.

<details>
<summary>Example</summary>

- **Stays with Sonnet**: "Rename this variable and update its uses."
- **Wakes Opus**: "Brainstorm the architecture for a URL shortener."

</details>

### #3: The Same Fix Keeps Failing

**The Problem**. An agent can keep retrying variations of an idea that doesn't work.

**The Fix** is an escalation rule: after two failed fixes for the same problem, Sonnet hands it to Opus along with what was tried and the errors.

### #4: You Should Know When Opus Wakes Up

**The Problem**. Opus costs more, and a silent handoff hides when you're paying for it.

**The Fix** is a wake notice. Before calling Opus, Claude is told to say why in one line:

```
Waking Opus: <reason>
```

> [!NOTE]
> Routing is prompt-based, so it is not guaranteed. Claude may handle a heavy task itself, delegate a small one, or skip the notice. Conflicting rules in your own `CLAUDE.md`, or other agents and plugins, may override it.

### Summary

Sonnet works. Opus thinks when asked. You get told when that happens.

## Reference

### Agents

- **[deep-thinker](./agents/deep-thinker.md)** (Opus): Heavy reasoning: brainstorming, architecture, planning, hard debugging, design reviews, and problems where two fixes have failed.
- **[checker](./agents/checker.md)** (Sonnet by default, read-only): Grades finished work or tries to break it.

### Skill

- **[/do-not-disturb-opus:ask](./skills/ask/SKILL.md)**: Picks the pattern from your words.

### Hook

- **[SessionStart](./hooks/hooks.json)**: Adds the [routing rules](./hooks/orchestrator.md) to the session on startup, resume, `/clear`, compaction and fork.

## Disable or uninstall

```bash
claude plugin disable do-not-disturb-opus@do-not-disturb-opus
claude plugin uninstall do-not-disturb-opus@do-not-disturb-opus
claude plugin marketplace remove do-not-disturb-opus
```

## License

MIT. See [LICENSE](LICENSE).
