---
description: "Check work, find weak spots, get several opinions, or plan and build. Describe what you need, or type nothing for a menu."
argument-hint: "[describe what you need]"
disable-model-invocation: true
---

Request: $ARGUMENTS

If the request is empty, ask with AskUserQuestion "What do you need?": Check my work / Find weak spots / Get several opinions / Plan and build something. Then, if the target is unclear, ask what to work on.

Otherwise pick the pattern from the user's words. Never ask them to name one. If two fit, take the cheaper.

| Pattern | Fits | Steps | Cost |
|---|---|---|---|
| Check | review, verify, "is this right" | `do-not-disturb-opus:checker` grades the work | low |
| Weak spots | "is this safe", edge cases, security, "what could go wrong" | `do-not-disturb-opus:checker`, told to break it | low |
| Opinions | choosing between options, "which", "what do you think" | three `do-not-disturb-opus:checker` calls in parallel, with the Agent `model` set to `opus`, `sonnet` and `haiku`; each gets the same question, is asked for a recommendation instead of a verdict, and does not see the others. Report where they agree, where they differ, and your decision | high, about 3-4x |
| Plan and build | "build", "add", "implement" something sizeable | `do-not-disturb-opus:deep-thinker` plans, you build and test, `do-not-disturb-opus:checker` compares the result with the plan | medium |

Rules:
- First say one line: "Using <pattern>: <agents>, <cost> cost". If Opus is involved, start it with "Waking Opus:".
- Before Opinions or Plan and build, end with one yes/no question: "Run <pattern>?" Yes means run that pattern with its agents. If the task looks too small for it, you may add that they can say no and you'll do it directly, but never make that the recommended choice or what "yes" means.
- Agents start without the chat history. Pass only the goal, constraints, file paths, the relevant diff and exact errors.
- After a FAIL, fix what is real and recheck once at most.
