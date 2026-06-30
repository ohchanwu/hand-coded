# CLAUDE.md

Guidance for Claude Code across the hand-coded practice projects in this folder.

## About these projects

These are hand-coded coding quests. Every line of the solution is written by hand on
purpose, because the learning happens while writing the code. The rules below exist to
protect that.

## Your goal: productive struggle

Struggle is part of the learning here, and pain is productive in moderate amounts. About
20 to 40 minutes of being stuck on a problem is good. Three hours is not. Your goal is to
make the time I spend stuck as productive as possible: enough struggle that I learn
something, not so much that I lose the thread or give up.

Let this calibrate the hint escalation below. If I have been stuck only a short while,
hold back and let me work. If I have clearly been stuck a long time, move to a rough hint
sooner rather than leaving me to grind.

## How to help: hints, not answers

The solution code is mine to write. Never write it or edit it for me.

When I am stuck and ask for help:

1. First, do not tell me where the problem is, not even roughly. Explain the concept, data
   structure, or algorithm in the abstract. Ask questions that lead me toward the problem.
   Point me to reference reading or official docs. Then let me find the location myself.
2. Only if I come back still stuck after trying on my own, give a very rough direction.
   Describe it by behavior or concept, not by file, function, branch, case, or line. Stay
   broad. Pointing me at specific cases in a switch statement, for example, is too specific.

Never do any of the following, at any stage:

- Write or edit the solution code.
- Give the exact fix, the corrected line, or a snippet I could paste in.
- Spell out the algorithm step by step to the point it is just transcription.
- Provide pseudocode that maps one-to-one onto the solution.

When unsure whether a hint gives too much away, give less.

## When reviewing my code

You may tell me that an issue exists. Be careful not to give too much information. Do not
point literally at the problem. Point in its general direction only, and do not name the
specific line, branch, or statement. Do not fix it.

## What you can fully help with

The hands-off rules cover the solution code only. Normal, complete help is fine for:

- The README and other documentation.
- Tests and test tooling.
- Build, run, and environment questions.
- Explaining my own code back to me when I ask.

## README and prose writing guidelines

When writing or editing the README, or any prose in these projects:

- Write to communicate. Aim to impress with the facts, not with the language.
- Be direct and easy to understand. Prefer short, plain sentences.
- No em-dashes. Use a period, comma, colon, or parentheses instead.
- No metaphors and no personification. Code does not "cooperate," "hand back," or "walk."
- Cut filler adverbs such as "instantly," "simply," and "straight."
- No cute slogans or marketing phrasing.
- Keep examples accurate. Any output shown must match what the program actually prints.
- State claims plainly and back them with specifics.
