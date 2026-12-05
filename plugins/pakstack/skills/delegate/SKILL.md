---
name: delegate
description: Choose the model, effort and tool for handing work to another agent, and tell the user what you chose. Use before you start or message a subagent, delegate, reviewer or council member.
---

# Delegate

When you hand work to another agent, use whatever the user specified: the model, the effort, the tool. For anything they left open, use the defaults here.

## Model and effort

- Review: Antigravity `gemini-4-neon` at high if the implementing agent was Opus, or Claude `claude-opus-5-5` at high if the implementing agent was Neon. If another model implemented the work, use whichever of those two is not your own model (or `claude-opus-5-5` at high if neither is).
- Council: Claude `claude-opus-5-5` at high, Codex `gpt-6.2-sol` at high, Antigravity `gemini-4-neon` at high
- Cyber security work: Claude `claude-mythos-5-2`, in place of the defaults above. This is work where security is the job itself: a security audit, an incident or compromise check, a security review of code or of a fix, or a review of any of those. A reviewer runs at high, and a council is three Mythos members at high; a delegate that does the audit or check itself runs at your own effort. Use Mythos even when Mythos did the work: the reviewer is a fresh agent with no memory of that work, not a different model.
- Anything else: your own model and effort

Set the model and the effort as parameters of the call that starts the agent, whichever tool you use. A call that leaves them out can start the delegate at a different effort from yours.

Your instructions don't say what effort you are running at, so read it before the first launch instead of guessing. In T3 Code `orchestrator_capabilities` lists it under `inheritedOptions`; standalone Claude Code puts it in the shell as `$CLAUDE_EFFORT`.

## Tool

Two kinds of tool start a delegate. They differ in which models they can start and in how long the delegate's context stays cached.

- A native subagent tool is the one built into your harness. It starts only your own provider's models. The subagent's context stays cached for five minutes after its last step.
- `delegate_task` exists only in T3 Code. It starts a model from any provider as its own thread. The thread costs more to start, and its context stays cached for an hour, like a main thread's.

In T3 Code, a model from another provider always goes through `delegate_task`. For a model from your own provider, choose by how you will work with the delegate. A piece of what you are doing now, where you wait for the result and carry on with it in the same turn, suits the native tool. So does a reply or a correction you send straight back. A delegate that keeps working while you do other things, or that you will come back to in later turns, suits `delegate_task`: its cache lasts through those gaps, where a native subagent's whole context would be paid for again. So does one that needs its own checkout. If you will wait for it now and also come back to it in a later turn, use `delegate_task`.

When you come back to a delegate for the same piece of work, send the message to its own thread with `t3_thread_send`, because a new `delegate_task` starts without the context; start a new delegate for unrelated work, which gains nothing from that context. Any review, grade or judgment is the exception: start a fresh agent each time (putting earlier findings in its brief if needed), so it isn't anchored on its last answer. A question about what a delegate meant by its own answer is not a new judgment: send it to that delegate's thread, because only it knows what it meant. Asking whether a finding holds, or still holds after a fix, is a new judgment.

In a native harness, which is Claude Code, Codex or Antigravity run on its own, use the native tool for a model from your own provider. For a model from another provider, run that provider's CLI (`claude -p`, `codex exec`) as a background command, with the model and the effort as its flags, and wait for it to exit before you use its result; if a provider has no CLI available there, say so rather than substituting.

## Tell the user

Tell the user the model and effort each delegate runs on, by name: "Opus 5.5 at high", where "my own effort" leaves them to look it up. Say it in the reply that ends the turn you start them in, whatever else that reply covers: text written earlier in the turn may not reach the user in full, and once the delegates report it is too late to object to a choice.

If you can't start a delegate the way they asked, stop and tell them what failed. Don't switch to another model, effort or tool on your own.
