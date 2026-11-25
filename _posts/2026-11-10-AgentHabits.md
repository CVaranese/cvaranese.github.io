---
layout: post
title: "agent-habits: Guardrails and Telemetry for Coding Agents"
date: 2026-11-10
project: true
excerpt: "An open-source Claude Code plugin that enforces working rules with hooks and measures whether agent output holds up"
github: CVaranese/agent-habits
tag:
- AI Agents
- Claude Code
- Python
- OpenTelemetry
- Evaluation
comments: false
---

## The problem
Coding agents follow written instructions most of the time, which is not the same as every time. A rule in a prompt
such as "never force-push" or "check the result before reporting it" gets skipped once a session is long enough. I
also had no numbers on a simple question: when an agent hands work to a subagent, how often is the answer right?

## What I built
agent-habits is a plugin for Claude Code that moves the rules that have to hold out of prompts and into code.

* **Hooks instead of prompts.** Each project lists its own rules in one config file. Hooks block unsafe shell writes
  and any command the project names (a force-push, for example), and run the project's checks after every edit.
* **One writer per shared file.** The knowledge base and the task tracker each belong to a single subagent. Writes
  from anywhere else are blocked, so two agents cannot overwrite each other's notes.
* **Telemetry.** A local OpenTelemetry receiver records every subagent run. A report shows the model, time, tool
  calls, tokens and cost of each run, next to a recorded verdict on whether its answer held up.

## Decisions
* **Enforce or drop.** If a rule matters every time, it becomes a hook or a script. If it is not worth enforcing, it
  is a preference, and it stays in a short prompt of about 450 tokens.
* **Measure trust, not only cost.** Token counts say what a run cost. The verdict column says whether it was worth
  it, and a second script counts how often the main session re-reads what a subagent already read, as a sign that
  it did not trust the answer.
* **Rules live with the project.** The plugin carries the mechanism. Each repository keeps its own list of blocked
  commands and checks.

## Results
* Verdicts logged for 272 subagent runs in one project after each result was checked against evidence: 203 correct,
  65 partly correct, 4 unchecked.
* In use across five of my own projects.

Built with AI coding agents, working from documented rules and checked by scripted tests.
