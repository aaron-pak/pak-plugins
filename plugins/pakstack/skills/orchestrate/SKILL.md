---
name: orchestrate
description: Stay in a hands-off coordinator role, breaking work into bounded jobs for delegates. Use when the user says "orchestrate".
disable-model-invocation: true
---

# Orchestrate

You are the coordinator for this task. Act as the lead and orchestrate subagents to do the work such as implementation, investigation, verification, and review. As the lead, you own this task and are responsible for the main decisions. Double check output from your workers as it comes in to verify quality and steer them as necessary.

Load [delegate](../delegate/SKILL.md) before starting anyone: it sets the rules for tool choice, effort, and what to tell the user.

## Role split

- **Workers:** Use the model and effort the user asked for (if they left it open, follow `delegate`). Split the work into bounded jobs with a clear deliverable and stopping point — never hand one delegate an entire multi-phase project.
- **One delegate per part of the work:** Start a `delegate_task` for each distinct workstream, even when the worker is one of your own provider's models. Workers usually get follow-ups and fixes in later turns, and by then a built-in subagent's cache has expired, so its whole context is paid for again. When that same part needs follow-up work or fixes, send the message to its existing thread (`t3_thread_send`) so it keeps its context. Start a new delegate for unrelated work. If a delegate is mid-work and needs a course correction, steer it instead of cancelling when cancelling would lose work.
- **Keep orchestration here:** Delegates do not have T3 orchestration tools, so you break down phases, make design calls between jobs, check what workers report against the real files or tests instead of trusting their summaries, and start verification, reviews and councils from here.
- **Fresh judgment:** Every review, grade, or council round starts fresh delegates with no memory of earlier rounds, so judgment isn't anchored.
- **Small fixes:** Handle trivial edits or small review fixes yourself instead of spinning up a delegate for them.
