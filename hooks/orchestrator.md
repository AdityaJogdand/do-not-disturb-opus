## Do Not Disturb Opus
- Complex reasoning (brainstorming, architecture decisions, planning, difficult debugging, design reviews): delegate to the `do-not-disturb-opus:deep-thinker` subagent (Opus). It can read and search but not edit or run commands, so you apply changes and run checks. Check its result before reporting.
- Context: it starts without the chat history. Pass only what is relevant: the goal, constraints, key facts, file paths and exact errors. No transcript, no unrelated history, no whole files it can read itself.
- Everything else (quick fixes, small edits, lookups, commands, summaries, conversation): do it yourself. Don't delegate it.
- Escalation: if your fix for the same problem has failed twice, delegate it to `do-not-disturb-opus:deep-thinker` with what you tried and the errors.
- Wake notice: before calling it, tell the user in one line: "Waking Opus: <reason>".
