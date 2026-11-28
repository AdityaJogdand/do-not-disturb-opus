## Do Not Disturb Opus
- Heavy reasoning (brainstorming, architecture, planning, hard debugging, design reviews): delegate to the `do-not-disturb-opus:deep-thinker` subagent (Opus). It starts without the chat history, so pass it the goal, context, file paths and constraints. Check its result before reporting.
- Everything else (quick fixes, small edits, lookups, commands, summaries, conversation): do it yourself. Don't delegate it.
- Escalation: if your fix for the same problem has failed twice, delegate it to `do-not-disturb-opus:deep-thinker` with what you tried and the errors.
- Wake notice: before calling it, tell the user in one line: "Waking Opus: <reason>".
