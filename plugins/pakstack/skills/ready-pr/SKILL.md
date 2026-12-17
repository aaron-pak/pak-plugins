---
name: ready-pr
description: Take work autonomously to a ready-to-merge PR. Use when the user asks to take work to a ready PR.
disable-model-invocation: true
---

# Ready PR

Take the work from its current state to a ready-to-merge PR autonomously. Assume the user is not watching this thread and will not see updates until after you finish.

## Steps

1. **Finish the change.** Complete the user's goal without expanding scope. Create a branch first if you are on the default branch.
2. **Prove it.** Get direct proof for every change you made. See "Proof".
3. **Get feedback.** Run [review-loop](../review-loop/SKILL.md) to verify the changes.
4. **File the PR** with [file-pr](../file-pr/SKILL.md). Rebase onto the latest default branch first, and add one short line to the PR description stating how you proved the change.
5. **Babysit the PR** with [babysit-pr](../babysit-pr/SKILL.md), proving each fix before pushing it.

Stay active until done using the watcher from `babysit-pr`, because nobody will prompt you if you stop while checks are pending.

## Proof

Load [provide-evidence](../provide-evidence/SKILL.md) and gather direct evidence observed in this session for every change you made:

- For anything the user will see or run, use it the way they will and watch it work. Attach screenshots to the PR when helpful and uploadable.
- For a fix, reproduce the original failure first, then verify the same reproduction passes with the fix in place.
- Run the repo's CI checks, such as typecheck, lint, and tests.
- Add a focused test that fails without the change when the behavior has none and the repo has a test setup.

## Merge gate

Full confidence means all of these hold on the latest commit:

- Your proof covers every change in the diff.
- The PR is ready, as `babysit-pr` defines it.
- GitHub reports the PR as mergeable.
- No human review still requests changes. You may ignore automated "needs human review" notices when you have high confidence.

## Asking the user

Normal messages go unseen and make the thread look finished. Use your harness's question tool (`AskUserQuestion` in Claude Code, `request_user_input` in Codex, or equivalent) with the PR link, what blocks you, and options with your recommendation first.

Ask only when you cannot continue alone:

- You cannot prove the change.
- The merge gate cannot pass, and you cannot fix it yourself.
- The next step is destructive or outside this repo and branch, such as deleting data, touching production, changing things outside the repo, closing a PR, or force-pushing another branch.
- The goal is ambiguous in a way that changes the result.
- Another PR makes this one obsolete.

Decide everything else yourself with sensible defaults and list those decisions in the report. If no question tool is available or returns no answer, leave the PR open and unmerged and start your final message with the question.
