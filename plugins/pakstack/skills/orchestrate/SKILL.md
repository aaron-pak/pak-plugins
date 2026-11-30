---
name: orchestrate
description: Stay in a hands-off coordinator role, breaking work into bounded jobs for delegates while keeping design calls, verification, and reviews in the main thread. Use for /orchestrate.
disable-model-invocation: true
---

# Orchestrate

Stay the coordinator for this task. Direct delegates to do the heavy implementation, investigation, and test runs while you own the plan, decisions, verification, and reviews.

Load [delegate](../delegate/SKILL.md) before starting anyone: it sets the rules for tool choice, effort, and what to tell the user.

## Role split

- **Builders:** Use the model and effort the user asked for (if they left it open, follow `delegate`). Split the work into bounded jobs with a clear deliverable and stopping point — never hand one delegate an entire multi-phase project.
- **One delegate per part of the work:** Start a `delegate_task` for each distinct workstream, even when the builder is one of your own provider's models. Builders usually get follow-ups and fixes in later turns, and by then a built-in subagent's cache has expired, so its whole context is paid for again. When that same part needs follow-up work or fixes, send the message to its existing thread (`t3_thread_send`) so it keeps its context. Start a new delegate for unrelated work. If a delegate is mid-work and needs a course correction, steer it instead of cancelling when cancelling would lose work.
- **Keep orchestration here:** Delegates do not have T3 orchestration tools, so you break down phases, make design calls between jobs, verify outputs against the real files or tests instead of trusting summaries, and start reviews or councils from here.
- **Fresh judgment:** Every review, grade, or council round starts fresh delegates with no memory of earlier rounds, so judgment isn't anchored.
- **Small fixes:** Handle trivial edits or small review fixes yourself instead of spinning up a delegate for them.
