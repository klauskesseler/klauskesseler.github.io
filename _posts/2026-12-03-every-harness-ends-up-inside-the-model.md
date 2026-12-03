---
layout: post
title: "Every harness ends up inside the model"
date: 2026-12-03 00:00:00 +0100
image: /images/harness-vacuum-comic.jpg
excerpt: "Google is offering $400,000 for open-source agent harnesses that do physical engineering. Software engineering already showed where harnesses end up: inside the next model."
---

![Comic: a giant vacuum cleaner labelled "The next model" has already swallowed software engineering: inside its clear canister, small blue robots work at desks under a sign reading "Software engineering". Its nozzle is now pulling blueprints and a hard hat off the tables of human engineers sitting "Physical-Engineering's Last Exam". A little further away, a knowledge worker sits on a desk labelled "Ontology", holding a coffee, and says: "Glad I'm not a harness! …or am I?" Caption: "Every harness ends up inside the model. Software went first."](/images/harness-vacuum-comic.jpg)

In November, Google and Mercor released Physical-Engineering's Last Exam (PLE): 85 tasks of real mechanical, electrical, civil and structural engineering work. Not textbook questions. Each task is a project folder of about 61 files: PDFs, spreadsheets, emails, CAD drawings, BIM models and superseded revisions. The agent has to work out which codes and documents govern, run the calculations and hand in deliverables a licensed engineer would sign off. Humanity's Last Exam tested knowledge, Agents' Last Exam tested digital work. This one tests the work that builds the physical world.

On Kaggle, Google is offering $400,000 in prizes for the best agent harnesses on PLE. A harness is everything around the model: the prompts, the tools and the loop that lets it work step by step. Each entry has to be open source and run on one of 11 models Google sponsors, most of them Gemini. Entries close on 5 January 2027.

My take: the harness is the part that won't last. Software engineering showed it. Most of the scaffolding we built around models in 2024 is inside the models now. Physical engineering is next in line, and a competition that makes people publish whatever still helps is a cheap way to learn what the next model has to absorb.

## Software went first

In August 2024, the best open-source scaffold got GPT-4o to 33.2% on SWE-bench Verified, the human-checked set of real GitHub issues. In October, Anthropic wrote that an agent's score on SWE-bench can vary significantly with the scaffolding around the same model, and published its own: a prompt and two general tools, at 49% with the upgraded Claude 3.5 Sonnet.

The team behind SWE-bench had built SWE-agent with a lot of emphasis on tools and special interfaces for the model. A year later they wrote that much of it wasn't needed any more, and shipped mini-SWE-agent: about 100 lines of Python, with no tool other than bash. It scores above 74% on the same benchmark. In November 2025, Claude Opus 4.5 passed 80%.

The same happened across the stack. Chain-of-thought prompting became models trained to reason before they answer. Custom tool interfaces became a shell. Every trick that worked around the model showed the labs what to train into the next one.

## Physical engineering is next

Physical-Engineering's Last Exam already shows the pattern. In the paper behind it, Google ran 14 models in seven public harnesses, among them Anthropic's Claude Code, OpenAI's Codex and Google's own Antigravity. The paper's verdict: the model matters far more than the harness. Models span about 50 points. For a fixed model, the harnesses span 0.7 to 12.1 points, with a median of 3.

The exam's public leaderboard has since added Google's newest models, and they are where the harness still matters:

- **Mature models barely move.** On the 56 hidden tasks, Claude Opus 5.5 scores between 46.4% and 48.6%, whichever of the seven harnesses runs it.
- **New models swing.** Gemini 4 Neon now leads the hidden tasks at 52.5%, with a 7.5-point range across harnesses. Gemini 4 Carbon scores 46.8% in Google's own Antigravity and 23.8% in OpenHands, an open-source harness.
- **Cost moves more than score.** Opus 5.5 costs $37.62 a task in Codex and $12.87 in OpenCode, for the same score within a point.

That's why I think the competition is a smart move. Every entry is an open-source harness around a sponsored model, mostly Gemini, and the top 100 are run on the hidden tasks. The models that still depend on their harness are Google's newest. Whatever lifts them ends up public, measured and reproducible. Google's stated goal is to help the research community measure and improve agents on physical engineering. Read with 2024 in mind, it is also a list of what the next Gemini has to learn. The competition is the nozzle.

## The arithmetic

Software engineering's exam next to physical engineering's:

| Exam | Date | Best score | Setup |
| --- | --- | --- | --- |
| SWE-bench Verified | Aug 2024 | 33.2% | GPT-4o, Agentless scaffold |
| SWE-bench Verified | Oct 2024 | 49% | Claude 3.5 Sonnet, a prompt and two tools |
| SWE-bench Verified | Nov 2025 | 80.9% | Claude Opus 4.5 |
| PLE, 56 hidden tasks | Nov 2026 | 48.3% | Claude Opus 5.5 in Claude Code |
| PLE, 56 hidden tasks | Dec 2026 | 52.5% | Gemini 4 Neon in Hermes |

Software's exam went from 49% to 80.9% in 13 months. If Physical-Engineering's Last Exam moves at the same pace from 52.5%, it passes 80% in late 2027.

That's a big if, for three reasons:

- **Hard constraints come first.** In PLE, points for code compliance and cost come only after a design passes every hard safety and feasibility check. On the co-authored tasks, the top configuration meets 91% of individual constraints, but only 41.3% of its deliverables pass every hard check. In software, a failed test costs a rerun. Here it's the beam that doesn't hold.
- **The disciplines differ.** For the paper's top configuration, Opus 5.5 in Claude Code across all 85 tasks: civil 69.9%, electrical 50.7%, structural 46.6%, mechanical 40.5%. Civil is much closer than mechanical.
- **Runs vary.** Three runs of the same task in the same harness differ by 15.4 points on average.

Per task, that configuration uses about 27 million tokens and 63 minutes, at $17.18. The cheap part is already cheap. The expensive part is the signature.

## Glad I'm not a harness. …or am I?

In my [last post](/2026/ask-the-ontology/) I argued: ask the ontology, not the model. So is an ontology just another harness waiting for the vacuum?

Partly. The build pipeline, the checks before load and the MCP server are harness. I expect a coding agent to write and maintain most of that soon, and I'd let it.

What the next model can't absorb is the content: the definitions a team agreed on, such as when a paid-for use case counts as delivered, and the facts in its own systems. A model can propose a schema. It can't know which customers paid. Physical engineering has the same split. Agents taking Physical-Engineering's Last Exam have to decide which documents and requirements govern. On a real project that's the client's brief, the current revision and the local code, and someone with a licence answers for the choice. That knowledge lives with the team, not in the weights.

So the ontology's code goes into the vacuum. Its content stays out, as long as someone keeps it current.

## What I'd do

1. **Build harnesses to be thrown away.** Keep them thin. On every model release, rerun your evals with and without each piece, and delete what no longer earns its place.
2. **Put the lasting work into evals.** The durable part of Physical-Engineering's Last Exam isn't a harness. It's 85 tasks with graders that check hard constraints before anything else.
3. **If you run an engineering practice, write your own last exam now.** Take 20 finished projects, their folders and the deliverables a licensed engineer signed, and script the hard checks. It tells you when a model is good enough for your work, and no lab can build it for you.
4. **Keep definitions and sign-off with people.** What counts as done, which code governs, who signs.
5. **Read every new "Last Exam" as a roadmap.** When a lab pays for an exam in a domain, that domain is next in line.

The harness is the part that gets swallowed. Your evals, your definitions and your signature are what stay outside.

## Sources

- Google Cloud blog, [Introducing Physical-Engineering's Last Exam for agents](https://cloud.google.com/blog/products/ai-machine-learning/introducing-physical-engineerings-last-exam-for-agents/), 3 November 2026: task design, grading, 91% and 41.3%, harness list.
- [PLE: Physical-Engineering's Last Exam](https://arxiv.org/abs/2610.30537), arXiv 2610.30537, October 2026: model and harness spreads (section 5.2, table 5), scores by discipline (table 3), cost, tokens and time per task, run-to-run variance.
- [PLE leaderboard](https://ple-bench.com/leaderboard), hidden test set of 56 tasks, as of 3 December 2026: Gemini 4 Neon, Gemini 4 Carbon and Claude Opus 5.5 by harness, with cost per task.
- Mercor, [Introducing Physical-Engineering's Last Exam (PLE) with Google Cloud AI Research](https://www.mercor.com/blog/introducing-physical-engineering-s-last-exam-ple-with-google-cloud-ai-research/), 3 November 2026: 48.3% on the hidden test set.
- Kaggle, [Google – Agent Harness on Physical-Engineering's Last Exam](https://www.kaggle.com/competitions/physical-engineerings-last-exam/overview): prizes, the 11 sponsored models, rules and deadline.
- Unite.AI, [Google Opens 85-Task Engineering Benchmark and Agent Competition](https://www.unite.ai/google-opens-85-task-engineering-benchmark-and-agent-competition/), November 2026: how entries are run on the hidden tasks.
- OpenAI, [Introducing SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/), 13 August 2024: GPT-4o at 33.2% with Agentless.
- Anthropic, [Raising the bar on SWE-bench Verified with Claude 3.5 Sonnet](https://www.anthropic.com/engineering/swe-bench-sonnet), October 2024.
- SWE-agent team, [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent): about 100 lines of Python, bash only.
- ITPro, [Anthropic announces Claude Opus 4.5, the new AI coding frontrunner](https://www.itpro.com/technology/artificial-intelligence/anthropic-announces-claude-opus-4-5-the-new-ai-coding-frontrunner), November 2025: 80.9% on SWE-bench Verified.
- OpenAI, [Learning to reason with LLMs](https://openai.com/index/learning-to-reason-with-llms/), 12 September 2024.
