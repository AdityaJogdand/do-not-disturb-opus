# do-not-disturb-opus

A Claude Code plugin. Your Sonnet main session does the small work itself. An Opus subagent is woken only for heavy reasoning or after two failed fixes, with a one-line wake notice.

## What it does

The plugin adds two things:

- A subagent, `do-not-disturb-opus:deep-thinker`, which runs on Opus.
- A SessionStart hook that adds routing instructions to the session (on startup, resume, `/clear` and compaction).

## How routing works

| Task | Handled by |
|------|------------|
| Quick fixes, small edits, lookups, commands, summaries, conversation | Main session (Sonnet) |
| Brainstorming, architecture, planning, hard debugging, design reviews | `deep-thinker` (Opus) |
| A problem where the main session's fix has failed twice | `deep-thinker` (Opus), given what was tried and the errors |

Before calling Opus, Claude is told to say in one line:

```
Waking Opus: <reason>
```

The subagent starts without the chat history, so the main session passes it the goal, context, file paths and constraints, then checks the result before reporting it.

## Requirements

- Claude Code
- A POSIX shell with `cat` (used by the hook)
- Access to Opus on your plan or API account

## Install

Inside Claude Code:

```
/plugin marketplace add AdityaJogdand/do-not-disturb-opus
/plugin install do-not-disturb-opus@do-not-disturb-opus
```

Or from a shell:

```
claude plugin marketplace add AdityaJogdand/do-not-disturb-opus
claude plugin install do-not-disturb-opus@do-not-disturb-opus
```

Local install, from a clone on disk:

```
git clone https://github.com/AdityaJogdand/do-not-disturb-opus.git
claude plugin marketplace add /path/to/do-not-disturb-opus
claude plugin install do-not-disturb-opus@do-not-disturb-opus
```

Restart Claude Code after installing.

## Set Sonnet as the main model

The plugin does not set the main model. Add this to `~/.claude/settings.json`:

```json
{ "model": "sonnet" }
```

Or start a single session with:

```
claude --model sonnet
```

## Example prompts

Stays in the main session:

- "Rename this variable and update its uses."
- "Run the tests and summarize the failures."

Should wake Opus:

- "Brainstorm the architecture for a URL shortener."
- "Review the design of this module before I build on it."
- "That's the second fix that didn't work. The test still fails."

## Disable or uninstall

```
claude plugin disable do-not-disturb-opus@do-not-disturb-opus
claude plugin uninstall do-not-disturb-opus@do-not-disturb-opus
claude plugin marketplace remove do-not-disturb-opus
```

## Limitations

- Routing is prompt-based, so it is not guaranteed. Claude may handle a heavy task itself, delegate a small one, or skip the wake notice.
- Conflicting rules in your own `CLAUDE.md`, or other agents and plugins, may override this routing.
- Opus costs more than Sonnet. Each wake adds to your usage.

## License

MIT. See [LICENSE](LICENSE).
