---
name: writing-skills
description: Write or revise an agent skill. Use when creating or revising a skill.
---

# Writing Skills

Write skills that give a capable model the guidance it needs and nothing more. An unnecessary or slightly off rule is worse than leaving that call to the model's default judgment.

## Decide what belongs in the skill

Design every skill alongside how it will be used, including the prompt around it and any higher-level skills that load it. Weigh what belongs in the skill itself versus what is better stated by the user in their prompt or layered on by a workflow skill.

Give each skill one clear job. Put general habits in small reusable skills without code or tool assumptions, and put domain rules, model picks, labels, and loops in the workflows that load them. Keep a skill focused on its own job so it does not steer unrelated parts of the response, like tone or prose length.

Start thin. Put only what the user asked for or a real mistake models make into the draft. Share any extra ideas separately as short proposals with a reason so the user can pick what they want.

Keep skill chains shallow and use direct relative links when one skill loads another, such as `[other-skill](../other-skill/SKILL.md)`. Check for conflicting rules across linked skills, remove wrapper skills once they no longer add unique value, and only split material into `references/` when it is large or conditional.

## Write for how models actually behave

Write for the user's goal and scope rather than their exact wording. Treat examples the user gives you as clues to their intent. Putting a single example into a skill often turns that one case into a rigid rule.

Describe the goal, context, and constraints when the model should use judgment, and give direct instructions where a specific action is required. Check which way each line pushes the model:

- **Watch for accidental tilt.** When leaving a choice to the model, explaining one option in more detail than the others nudges the model toward it. Favor an option only when the user does.
- **Balance both sides.** If a skill guards against two opposite mistakes, name both so avoiding one does not push the model into the other.
- **Avoid empty buckets.** Only require named sections, labels, or scores when each one changes what happens next. Otherwise models invent content or inflate minor points to fill them.
- **Handle limits cleanly.** Models treat numbers as targets, so choose them on purpose and state what to do when a cap is reached.

Keep skills portable across machines and harnesses. Do not rely on the user's personal instruction files, and do not repeat built-in harness rules or tool docs. When drawing from external prompts or docs, take the useful practices without copying unnecessary restrictions.

Write in plain, direct language. Avoid idioms, vague jargon, and run-on sentences. Use tables for lookups, code blocks for exact commands, and short paragraphs for judgment. Trim a skill by cutting fluff and boilerplate, never by compressing readable layout into dense blocks just to save lines.

Open the body with the guidance itself rather than a "when to use" section or a summary of the skill. Leave `user-invocable` enabled unless there is a real reason to hide the skill from the user. When writing or editing the description, read [references/descriptions.md](references/descriptions.md).

## Revise and test

Read the skill as the model that has to follow it across a few different situations, or ask a fresh agent to review it with the user's own words. Check for the faults that show up most often: a blurry job or boundary, unnecessary rules or duplicated harness docs, accidental directional tilt, unclear or cramped prose, and unintended effects on unrelated parts of the response. For subtle behavioral skills, show realistic example replies with and without the skill so bloat or unwanted tone shifts show up right away.

When the user gives feedback, fix the underlying issue without overcorrecting to the opposite extreme. If you keep debating edge cases or labels across several turns, stop adding rules and check whether the skill has the wrong job or boundary. After merging skills or making heavy edits, rewrite the file cleanly so it reads as one piece.

When presenting a draft or revision, briefly explain the reason behind the key rules or changes and note what you left alone.
