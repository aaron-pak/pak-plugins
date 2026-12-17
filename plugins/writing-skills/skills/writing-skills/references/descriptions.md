# Writing skill descriptions

A skill description is a short routing pointer in the always-loaded skill catalog, not a mini-summary of the skill body. Keep it to one concise line: what the skill is for, followed by "Use when" and the natural trigger.

Describe the core intent, not the body's mechanics. Leave out workflow steps, output formats, edge-case rules, and scope limits that belong in the body. Packing body details into the description wastes context on every turn and makes a general skill look narrower than it is.

Keep the "Use when" clause simple. Name the plain phrase or situation that should load the skill, and trust a capable model to recognize it. Do not stack synonym lists or add defensive exclusions against hypothetical false triggers unless real misfires show up in use. Leave out the `/<skill>` command, since invoking it loads the skill anyway.

Keep the "Use when" clause even when `disable-model-invocation: true` is set, so model invocation can be toggled on or off later without rewriting the description.
