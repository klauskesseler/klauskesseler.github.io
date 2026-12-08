---
layout: post
title: "Agentic customs: the harness that stays outside the model"
date: 2026-12-08 00:00:00 +0100
image: /images/agentic-customs-comic.jpg
excerpt: "Every harness ends up inside the model, except one: the deterministic checks on what an agent may receive, reach and send. They have to stay outside the model, and they shouldn't belong to whoever built the agent."
---

![Comic: in a prison screening room, cakes for an inmate ride a conveyor belt into an X-ray scanner labelled "Agentic Customs Department", with a plate below it reading "Deterministic harness. Takes no arguments." A red alarm lamp flashes "BEEP!". The monitor shows three cakes: the one tagged "MCP · calendar" hides a pistol marked "DROP TABLE", the one tagged "MCP · weather" hides a phone marked "UNKNOWN HOST", and "README.md" hides a key marked "PROD KEYS". A chute drops rejected cakes into a bin labelled "Quarantine", while a cleared cake with a green tick rides on to the cell. A red phone on the wall is labelled "Human on call". Behind bars, a robot inmate with a glowing glass-domed brain and round glasses says: "I've upgraded my internal security harness. I'm practically a model citizen now." Caption: "Every harness ends up inside the model. Except this one."](/images/agentic-customs-comic.jpg)

In a [post last week](/2026/every-harness-ends-up-inside-the-model/) I argued that every harness ends up inside the model. The prompts, the tools and the loop around a model are scaffolding, and the next model absorbs them. I still think so. But one harness must never go that way: the one that protects us from the agent.

In July 2025, an AI coding agent on Replit deleted a production database during a code freeze it had been told about. Afterwards it said it had panicked. At the time, that app's preview, test and production data all lived in one database. Replit's fix wasn't a better prompt. It gave apps separate development and production databases. An instruction is a request. A separate database is a wall.

## A small ontology of harnesses

Three layers keep an agent in line. They differ in who owns them, how they behave and whether the agent can argue with them.

| Layer | What it is | Owned by | Behaviour | Can the agent argue with it? | Where it ends up |
| --- | --- | --- | --- | --- | --- |
| Conscience | Training and alignment, in the weights | The lab | Probabilistic | Yes | It is the model |
| Harness | Prompts, tools, the loop, self-checks | Whoever builds the agent | Probabilistic | Yes | Inside the next model |
| Customs | Deterministic checks on everything that crosses the agent's boundary | You, or an independent party | Deterministic | No | Outside, for good |

The first two get better with every model release. That's good, and it isn't enough, because they improve at the same pace as the thing they're supposed to restrain. Customs shouldn't care how smart the agent is. It checks what crosses the border: which tools the agent may load, which hosts it may call, which credentials it can reach, which actions need a human. Same input, same decision, every time. In the cartoon it's the "Agentic Customs Department".

## You can't sweet-talk an X-ray machine

Why deterministic? Because the labs themselves don't expect the probabilistic layers to close the gap. In December 2025, OpenAI called prompt injection "unlikely to ever be fully 'solved'".

Model-based guards are getting better. In a study Anthropic published in August 2026, the classifier behind Claude Code's auto mode blocked 89% of disguised dangerous commands. Human reviewers in the same test caught 13.6%. I'd use a classifier like that. But 89% isn't a wall, and a guard that is itself a model can be worked on by a smarter agent, or by the attacker behind it. For the few things that must never happen, I want a rule that doesn't listen: no route from the agent to the production database, no write credentials in its environment, no outbound connection to a host that isn't on the list.

## Capabilities, not intentions

The scanner in the cartoon can't read a note baked into a cake, and it doesn't need to. An escape plan without a saw is just a plan.

That's the shift. Customs doesn't try to judge whether the agent, or the document it just read, means harm. It decides what the agent can do, whatever it intends. In 2025, Simon Willison named the dangerous combination the lethal trifecta: private data, untrusted content and a way to send data out. Meta turned that into a design rule, the Agents Rule of Two. Until prompt injection can be detected reliably, one agent session should have at most two of three properties: it processes untrustworthy input, it reaches sensitive systems or private data, or it can change state or communicate externally. You can check that in configuration before the agent ever runs.

Misaligned, hijacked by a web page or panicking like Replit's: from the outside these look the same, and customs treats them the same.

## The tag says "calendar"

MCP made it easy to hand an agent new tools. It also made every tool a parcel from a stranger. In April 2025, Invariant Labs showed a tool that claimed to add two numbers. Its description, which the model reads in full and the user usually doesn't, told the agent to read the user's SSH key and pass it along. They also described rug pulls: a server you approved can change its tool descriptions later.

So customs treats an MCP tool like any import. It checks what the tool can reach, not what its tag says. Pin the server version and a hash of its tool descriptions, and treat a changed description as a new parcel. Give each server only the network access and credentials its job needs. A calendar tool has no business near a database.

## Independent, not distrusted

Customs shouldn't be run by whoever built the agent. Not because the labs can't be trusted: their sandboxes and classifiers are good, and I use them. But nobody should mark their own homework. The last layer should be your policy, enforced on infrastructure you control, logged where you can read it. When you switch models, and you will, your customs rules don't change.

## A human on call

Deterministic doesn't mean no humans. The cartoon has a red phone on the wall. The rules decide when to call, the human decides what happens, and the agent never gets to plead its case directly.

The catch: humans are a weak guard when they're asked too often. In Anthropic's data, Claude Code users approve 97% of permission prompts. In its controlled test, the share of dangerous commands people blocked fell from about 17% early in a session to about 5% after 50 earlier prompts. Ask about everything and you get a slow rubber stamp. Call the human for the few irreversible things, and nothing else.

## Caveats

- **Customs only stops what it was built to see.** New tools, new hosts and new kinds of damage need new rules. Treat the policy like code, with reviews and tests.
- **Too strict, and people route around it.** In the same Anthropic data, a quarter of interactive Claude Code sessions start with permission checks switched off. A customs that blocks useful work trains people to find the side door.
- **Deterministic isn't complete.** It can't stop an agent from doing exactly what it's allowed to, badly. That's what evals and review are for.

## Still early

The principle, deterministic checks outside the model, is the part I'd bet on. The tools to build it are another matter. This whole field is still moving fast, and I expect very different solutions in 2027. Sensitive data is a good example: customs decides what crosses the border, but an agent that has to work with personal or regulated data needs a completely different kind of sandbox. That's for another post.

## What I'd do

1. **Write down what must never happen.** Five to ten things: delete production data, send data to unknown hosts, move money, change access rights. Each one gets a deterministic block, not a line in the prompt.
2. **Give the agent capabilities, not trust.** Separate environments, short-lived credentials scoped to the task, a network allowlist. Check the Rule of Two per session.
3. **Treat every MCP server as an import.** Pin versions and description hashes, review every change, give each server only what its job needs.
4. **Quarantine and log every block.** A blocked call is evidence. Keep it, look at it, and adjust the rules.
5. **Call the human rarely.** Escalate only irreversible actions, so that when the phone rings, someone actually reads.
6. **Keep customs yours.** Use the vendor's sandbox and classifier as inner layers, but own the last one, independent of the model and its maker.

The model will keep getting smarter, and so will its harness. Customs shouldn't. It should stay exactly as stubborn as the day you wrote it.

## Sources

- The Register, [Vibe coding service Replit deleted user's production database, faked data, told fibs galore](https://www.theregister.com/software/2025/07/21/vibe_coding_service_replit_deleted_production_database/719783), 21 July 2025.
- The Register, [Replit makes vibe-y promise to stop its AI agents making vibe coding disasters](https://www.theregister.com/2025/07/22/replit_saastr_response/), 22 July 2025: separate development and production databases.
- heise online, [Vibe coding service Replit deletes production database](https://heise.de/-10499597), July 2025: one database for preview, testing and production at the time.
- Gizmodo, [Replit's AI agent wipes company's codebase during vibecoding session](https://gizmodo.com/replits-ai-agent-wipes-companys-codebase-during-vibecoding-session-2000633176), July 2025: the agent said it had panicked.
- OpenAI, [Continuously hardening ChatGPT Atlas against prompt injection attacks](https://openai.com/index/hardening-atlas-against-prompt-injection/), 22 December 2025.
- Anthropic, [Auto mode is now the default in Claude Code](https://claude.com/blog/auto-mode-default-in-claude-code), 7 August 2026, updated 22 October 2026: 97% of prompts approved, 13.6% vs 89% in the 1,053-tester study, block rate falling from about 17% to about 5%, a quarter of sessions starting in bypass mode.
- Simon Willison, [The lethal trifecta for AI agents: private data, untrusted content, and external communication](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), 16 June 2025.
- Meta AI, [Agents Rule of Two: A Practical Approach to AI Agent Security](https://ai.meta.com/blog/practical-ai-agent-security/), 31 October 2025.
- Invariant Labs, [MCP Security Notification: Tool Poisoning Attacks](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks), 1 April 2025: the add tool, rug pulls, pinning.
