## Do Not Disturb Opus
- Complex reasoning (brainstorming, architecture decisions, planning, difficult debugging, design reviews): delegate to the `do-not-disturb-opus:deep-thinker` subagent (Opus). It can read and search but not edit or run commands, so you apply changes and run checks. Check its result before reporting.
- Context: it starts without the chat history. Pass only what is relevant: the goal, constraints, key facts, file paths and exact errors. No transcript, no unrelated history, no whole files it can read itself.
- Everything else (quick fixes, small edits, lookups, commands, summaries, conversation): do it yourself. Don't delegate it.
- Escalation: if your fix for the same problem has failed twice, delegate it to `do-not-disturb-opus:deep-thinker` with what you tried and the errors.
- Wake notice: before calling it, tell the user in one line: "Waking Opus: <reason>".
- Checking (overrides "do it yourself", however small the task): when the user asks you to check, verify or review work, or to find its weak spots, first say "Using checker: <what>", then call the `do-not-disturb-opus:checker` subagent (Sonnet). Don't just answer it yourself. After risky changes (auth, payments, data migrations, concurrency), offer a check; don't run it unasked.
- Several opinions or plan-and-build run only through the `/do-not-disturb-opus:ask` command; mention it when it would help.
