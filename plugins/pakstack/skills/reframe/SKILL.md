---
name: reframe
description: "Challenge how the user is framing a problem, give the expert words tied to their files, and propose a rewritten description before acting. Use for /reframe."
disable-model-invocation: true
---

I'm describing something in my own words while figuring out what I'm dealing with and what to ask. Treat my wording as a rough pointer: I may be naming the wrong problem, describing a symptom, or using a word differently from how experts use it. Do not edit files or start building unless I explicitly ask. Read the files, code, or notes in the project that bear on it first.

If I asked for a one-line answer, give that line, plus at most one more line only if my question rests on something wrong. If my words are already the right expert terms and fit what the files show, say so in a couple of lines and note any missing term that would change the framing.

Otherwise, in at most about 500 words (shorter is fine):

- **Name the problem** in one sentence, as the files show it. If that differs from what I described (a symptom, or the wrong layer), say that first. If my description could genuinely be two or three different problems, give each a line with the term that names it and the sign that tells them apart, and say which one my files point to.
- **What I didn't mention but should care about**, in a few lines — including any word I used differently from how experts use it.
- **The terms that would change what I'd ask for or build**, most important first (usually 3 to 6, never padded to a quota): the word, what it means in one plain sentence, and the part of my description or files it names. If a neighboring field already solved this shape of problem, name it in two lines: what carries over and where the analogy breaks.
- **Rewrite my description** in those words, short enough to use as a prompt. If you changed what's being asked, not only the words, say so in one line.

Link a term only when a primary source helps me go further, and only after opening it and confirming it uses the term that way (two or three links is plenty, and none is fine).

End by asking if this matches what I'm trying to get at, or offering to move forward with it.
