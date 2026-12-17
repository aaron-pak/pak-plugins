---
name: babysit-pr
description: Monitor a pull request through CI and review until it is ready. Use when the user asks to babysit or watch a PR.
---

# Babysit PR

Watch a pull request through review and CI until it is ready. Fix what fails, answer what reviewers raise, and keep the branch up to date with its base.

## Waiting

Never write your own polling loop or `sleep` loop. Use one watcher per PR: `watch_pull_request` in T3 Code, and `pr-wait` everywhere else. Never run both on the same PR, since every watcher on a GitHub account shares one rate limit.

### In T3 Code

A wake-up from `watch_pull_request` only means something changed, and it reports conflicts rather than `BEHIND`. Check that the PR is actually ready yourself before stopping.

If it reports `"Stopped watching, could not read it"`, GitHub's GraphQL limit is usually exhausted. Run `gh api rate_limit --jq .resources.graphql` before watching again. If `remaining` is near 0, wait for `reset` with one background command instead of retrying in a tight loop.

### Everywhere else

Wait with `scripts/pr-wait` from this skill's directory, using its absolute path:

```bash
pr-wait <pr> [--repo owner/name] [--until ready|green|any-change]
```

Default `--until` is `ready`. It prints one line per real event and exits 0 when met or merged, 1 when action is needed, and 2 on bad input or if another watcher already holds the lock.

In Claude Code, run it with the Monitor tool (`timeout_ms: 3600000`) so each event line wakes you. Without a monitor, run it as one long command and let it exit on its own.

Restart it after pushes, exit 1 handling, and resumes. It saves state so events in between are not lost. Never start a second watcher if another process already watches the PR.

With either watcher, end your turn quietly when an event needs no action. Never post filler comments or say "still waiting".

## GitHub rate limits

`gh pr create`, `gh pr view`, and `gh pr checks` use GraphQL. When GraphQL is exhausted, use the separate REST limit instead: `gh api repos/<owner>/<repo>/pulls/<n>` for PR state, and `gh api repos/<owner>/<repo>/commits/<sha>/check-runs` for checks.

## Reviews and CI fixes

Only act on checks and comments newer than the latest push. Verify bot findings against the real code before changing anything.

Re-run an apparent infrastructure flake at most once, and cap repeated fix attempts on the same failing check at 3 before escalating to the user. Batch nearby CI failures into one fix when practical instead of pushing a separate commit for each failure.

Review bots are advisory, so do not wait for a bot to comment. When declining feedback, reply with a written reason and resolve the comment. Use [leaving-pr-comments](../leaving-pr-comments/SKILL.md) for every comment posted on the user's behalf.

Keep fixes within the scope of the user's goal. Fix real bugs in the intended behavior, and decline scope-expanding extras with a written reason as follow-ups.

## Base branch and merging

A PR is ready when, on the latest head, required checks are green (or every check when the base requires none), no review thread is unresolved, and the branch is not `BEHIND` or `DIRTY`. Rebase onto the base branch when needed.

If an overlapping PR makes this one obsolete, stop watching, report it to the user, and ask before closing unless closure was already authorized.

Stop when the PR is ready. Merge only when the user explicitly asked for it; otherwise report it ready. Right before merging, run `git fetch` and confirm the PR is not `BEHIND` or `DIRTY` and that no new base commits touched this PR's files since the last green run. If they did, rebase, push, and wait for green again.
