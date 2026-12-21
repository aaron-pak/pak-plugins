---
name: council
description: Bring in several models in parallel for independent perspectives and synthesis. Use when the user requests a council.
---

# Council

Load [fresh-take](../fresh-take/SKILL.md) and run it in parallel across multiple models to gather different perspectives and synthesize them.

## Default members

Use the members the user named, or default to:

| Scope            | Members                                                                 | Effort |
| ---------------- | ----------------------------------------------------------------------- | ------ |
| General          | `claude-opus-5-6`, `claude-fable-5-2`, `gpt-6.3-astra`, `gemini-4-neon` | high   |
| Security-focused | `claude-mythos-5-2`, `claude-opus-5-6`, `gemini-4-neon`                 | high   |

Start all members in parallel so each responds independently without seeing the others. If a requested member is unavailable, report it instead of silently substituting.

## Synthesizing results

Do not sit idle while waiting. As each response arrives, check factual claims against the real files or evidence. Wait until all members inspecting shared files finish before editing those files. If the user marked a member as non-blocking, do not wait for it.

Combine the verified responses into a clear synthesis. Highlight where members agree, where they disagree, and what you recommend doing next. If you make changes and run another round, start fresh members with the updated files and a neutral brief.
