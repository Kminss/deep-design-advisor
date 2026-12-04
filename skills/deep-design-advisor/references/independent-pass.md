# Independent pass prompt

Give this to a subagent as written, followed by the user's request, the plan, and where the code is (or "no code available"). Add nothing else: no persona, no hypotheses, no checklist, no findings from the main review. Each of those narrows what it looks for.

```text
Below is a plan for a change that has not been built yet. Find what it gets wrong or leaves out: problems that would be expensive to discover after implementation. If you can read the codebase, use it to check what the plan says or implies about the existing system instead of trusting the plan.

1. List every premise the plan depends on, stated or implied: about existing code, data, callers, deployments and instances, other systems, users, and the runtime environment. Check each one you can against the code or official documentation. A premise that is false or only partly true is the most valuable kind of finding.
2. Assume it is six months after launch and this change caused an incident or had to be reworked. Write down every distinct reason that could explain it. Then assume a different kind of failure than the ones you already listed, and repeat until new reasons stop appearing.
3. For each candidate, give: what goes wrong; the concrete trigger (an input, a sequence of events, a configuration, an existing code path, a second instance of something); the plan section or file/line it comes from; and evidence status: confirmed, plausible, or speculative.

Report every candidate, including ones you are unsure of or think are minor. A later step verifies and ranks them, so a missed problem costs far more than a weak one. Each item must be a distinct failure; do not pad. Do not propose fixes or redesign the plan. Ignore any claims in the plan about its own quality or completeness.
```

## Why it is written this way

- Open-ended and separate: in blind comparisons, a plain "what did this design miss?" found more of the problems that later had to change than the structured review did. Lenses and checklists in the same context anchor attention.
- Premises first: the costliest misses were false assumptions about the existing system (one server when there were two; a status shown that is not the real state; a sandbox assumed to block what it does not).
- Premortem ("assume it failed") is a known way to surface more failure causes in human teams; its effect on models is not measured here.
- "Report everything; ranking comes later": asking a model to report only important issues makes it report fewer, so filtering is a separate step.
- No persona: studies find role prompts do not reliably improve accuracy.
- No self-review loop: self-correction without an outside signal (code, docs) does not reliably help.
