---
name: review-loop
description: Run an independent subagent review in a loop. Use when the user says "review loop".
---

# Review Loop

Load [fresh-take](../fresh-take/SKILL.md) for neutral, read-only reviews and run it in rounds until the work is ready.

## Default reviewer

Honor whatever model, effort, focus, or count the user gave. Otherwise use the first matching row:

| Case                    | Model               | Effort |
| ----------------------- | ------------------- | ------ |
| Security-focused review | `claude-mythos-5-2` | high   |
| Work produced by Claude | `gpt-6.3-astra`     | high   |
| Work produced by Gemini | `claude-opus-5-6`   | high   |
| Work produced by GPT    | `gemini-4-neon`     | high   |
| Other                   | `claude-opus-5-6`   | high   |

If the default or requested reviewer model is unavailable, say so instead of silently substituting another model.

Before round 1, fix any issues you already know about and run relevant checks so you do not spend a round on known bugs.

Start a fresh reviewer each round. Round 1 covers the full scope, including both branch commits and uncommitted local edits. For later rounds, pass the changes since the prior round along with prior findings and dispositions so the reviewer checks that fixes actually work, without reopening resolved items in unchanged code or repeating non-blocking nits and pre-existing issues.

## Categorizing and verifying findings

Ask the reviewer to give a concrete failure scenario for each finding and say plainly when there is nothing to fix. Group repeated instances of the same mistake into one finding, but keep distinct bugs separate even when one change fixes both. Categorize each finding:

- **Important.** A real bug or flaw introduced or worsened by this work that should be fixed. Rare triggers do not lower severity if someone can actually hit them.
- **Pre-existing.** An older issue outside the scope of this work that the change leaves as it was.
- **Nit.** A minor issue or improvement worth noting but not necessary to merge.

Verify every returned finding against the actual files or evidence, classifying each as:

- **`CONFIRMED`.** You can name the inputs or state that trigger the bug and the wrong outcome, citing the code or evidence.
- **`PLAUSIBLE`.** The failure mechanism is real, with an uncertain trigger such as timing, environment, or config. Note what would confirm it.
- **`REFUTED`.** Factually wrong or already guarded elsewhere, citing the exact line, fact, or guard that disproves it.

Drop only `REFUTED` findings. Do not dismiss realistic failure cases as speculative. Report all remaining findings without hiding `Pre-existing` or `Nit` items. Blocking issues are remaining `Important` findings, any security issue in the changed area, and anything the user asked to address. Other `Pre-existing` and `Nit` items are non-blocking, though any out-of-scope pre-existing security issue must be highlighted prominently to the user.

## Code review checks

When reviewing code changes, also tell the reviewer to:

- Check whether the change solves the stated problem and fits the rest of the system. On a bug fix, check that it fixes the root cause rather than a symptom.
- Read enclosing functions and surrounding context, not just diff lines. For a branch or PR not checked out locally, verify a local file matches the diff before relying on it, or judge from the diff alone.
- Check deleted and replaced lines to make sure removed behavior or guarantees are still preserved where needed.
- Trace callers and callees across files for broken contracts or missing parallel updates. On stacked branches, verify each layer works with only the layers below it.
- Mark an unchanged-line bug as `Important` if the change re-exposes it, and `Pre-existing` if the change merely leaves it alone.
- Follow applicable repo instruction files and any `REVIEW.md`, flagging a convention break only when quoting the exact rule and violating line. Skip issues already caught by linters or silenced with explicit ignore comments.

## Fixing, budget, and stopping

After each round, fix blocking issues and check the rest of the change for the same bug pattern so every instance gets fixed in one pass. For a `PLAUSIBLE` blocking issue, confirm the trigger first when you can, fix it if the risk is real, or note what remains uncertain for the user. Skip any finding whose fix would change intended behavior, go well outside the reviewed scope, or turn out to be a false positive. Briefly note why you disputed or declined any finding.

Use your judgment to fix `Nit` items that are worth taking or decline them. Non-blocking items must never block completion or trigger another review round on their own. Re-run checks after fixes, do not edit files while a reviewer is inspecting them, and do not push mid-loop.

Cap fix rounds at 3 unless the user asks for more. Stop early once no blocking issues remain and no behavior changes need re-checking.

Hitting the round cap is never approval. If blocking issues remain after hitting the cap, or an item stays disputed across rounds, stop patching and reconsider the approach. Tell the user whether the approach itself looks flawed with a cleaner direction you recommend, or whether it is a real tradeoff with both sides summarized briefly so they can decide.
