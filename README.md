# Hand-coded

A collection of challenges I built by hand. Every line of solution code in the subrepos here
was written without AI generating or editing it.

## Challenges

Each challenge below lives in its own repository with its own history and remote. They are
linked here, not stored in this repo, so this README is the index to them.

- [ninefive-lru-cache-go](https://github.com/ohchanwu/ninefive-lru-cache-go):
  least-recently-used cache in Go with O(1) `GET` and `SET`. First completed quest on
  [ninefive](https://www.95ninefive.dev/).
- [ninefive-git-go](https://github.com/ohchanwu/ninefive-git-go): a Go reimplementation of
  git's plumbing commands (`init`, `hash-object`, `cat-file`, `ls-tree`). Another ninefive
  quest.
- [codecrafters-claude-code-go](https://github.com/ohchanwu/codecrafters-claude-code-go):
  the "Build Your Own Claude Code" challenge on
  [CodeCrafters](https://codecrafters.io/challenges/claude-code), an LLM-powered coding
  assistant built from scratch in Go.
- [algorithm-practice](https://github.com/ohchanwu/algorithm-practice): a collection of my
  solutions to online algorithm problems. Recently, I've switched my language of choice
  from Python to Java.
- [bootcamp-java-exercises](https://github.com/ohchanwu/bootcamp-java-exercises):

## Why hand-code in the age of agentic AI

The short version: because the meta-skill of working through code without help is the one
AI most reliably erodes, and the research backing that claim is no longer thin.

### What the studies show

Anthropic ran a randomized controlled trial with 52 developers learning a new Python
library. The AI-assisted group scored 17% lower on comprehension, the equivalent of nearly
two letter grades, and the gap was widest on debugging questions. A 2025 Microsoft and
Carnegie Mellon study found that the more people leaned on AI tools, the less critical
thinking they engaged in. Industry reporting picks up the same pattern at the human level:
junior developers who lean on AI from day one risk plateauing as "permanent beginners,"
productive in the short term but unable to grow into senior roles.

The mechanism is straightforward. Coding by hand forces you to build what Peter Naur
called a _theory_ of the program, a working mental model of how the parts relate. An agent
generates correct-looking output without that theory, so the theory never forms in you
either.

### What senior engineers say

The skills that gain value in 2026 are the ones hand-coding builds. Gergely Orosz argues
recent models can write roughly 90% of code for many tasks, and that what becomes valuable
instead is engineering judgment, tech leadership, and product thinking. MIT's Missing
Semester frames the agent as "an intern that will require guidance, and will occasionally
do the wrong thing and need to be corrected." That role is impossible without underlying
fluency. You cannot review code you cannot read, and you cannot redirect an agent off a
wrong path you would not have spotted yourself.

Orosz, who has mostly stopped writing code by hand because agents do it as fast, still
opens the IDE because he likes to _know_ that he can. Even the strongest "AI does it all"
voice keeps the capability in reserve.

### The protocol the literature converges on

Three prescriptions show up across the writing:

1. Time-boxed independent struggle before reaching for AI. Addy Osmani recommends 15 to 30
   minutes alone first. The challenges here use 20 to 40.
2. AI for concepts, not for code. In Anthropic's study, high-scoring participants asked AI
   conceptual questions or follow-ups about generated code. Low scorers delegated and let
   comprehension slip.
3. Periodic AI-off practice. Osmani calls this "No-AI Days." Missing Semester recommends
   doing the same task four ways (by hand, with autocomplete, in chat, with an agent) and
   comparing. A hand-coded quest is structurally that.

### The honest counterpoint

Not every problem rewards a hand-coded pass. An LRU cache is high-learning-density work. A
CRUD endpoint or a glue script generally is not. If the goal is the artifact, agents win
on speed. If the goal is the mental model, hand-coding wins on retention. The skill is
being deliberate about which is which. The challenges in this repo are the first kind:
fundamentals, classic data structures and algorithms, and systems-level exercises where
the bug hunt itself is the point.

## How I use AI on these challenges

AI is a tutor, not an autocomplete. Hints, not answers. When I am stuck, it explains
concepts and points me to references. It does not write the solution code or tell me where
to look until I have tried on my own. For documentation, tests, and tooling, it helps
fully.

The exact rules I give to Claude live in [CLAUDE.md](./CLAUDE.md): the two-stage hint
escalation, the productive-struggle calibration, the prose-writing guidelines used in
these READMEs. Read that file if you want the specifics.

## Sources

- Anthropic, [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills)
- Addy Osmani, [Avoiding Skill Atrophy in the Age of AI](https://addyo.substack.com/p/avoiding-skill-atrophy-in-the-age)
- Gergely Orosz, [When AI writes almost all code, what happens to software engineering?](https://newsletter.pragmaticengineer.com/p/when-ai-writes-almost-all-code-what)
- MIT, [Missing Semester: Agentic Coding (2026)](https://missing.csail.mit.edu/2026/agentic-coding/)
- ITPro, ['We're trading deep understanding for quick fixes'](https://www.itpro.com/software/development/junior-developer-ai-tools-coding-skills)
