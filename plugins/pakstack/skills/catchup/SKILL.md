---
name: catchup
description: Reconstruct where work currently stands without changing anything. Use when the user asks to catch up or asks for the status of work.
---

# Catch up

Reconstruct the current state of the work the user is asking about, brief them on it, and stop. Read and inspect whatever you need, but leave files, branches, and running work untouched.

The user runs many threads in parallel and rarely watches them run. They come back minutes or weeks later without seeing the tool calls, reasoning, or dead ends, so assume their last message is the last thing they know. Write your reply so they can decide what happens next without opening a thread, diff, or pull request.

The work can be in this thread or elsewhere, and a single task may span multiple threads, restarts, or uncommitted changes. If it is unclear which work the user means, ask. Follow the work to its latest state, use earlier history to explain how it got there, and say plainly if the current state drifted from what the user originally asked for.

A thread only reflects what was true when it was written. Check live state for anything important that could have changed since then, adjusting how thoroughly you check to how long the work has sat. When live state disagrees with an earlier thread, report the live state.

Follow [brief](../brief/SKILL.md) to write the report. If nothing is waiting on the user, end with one short line saying what you would do next and why.
