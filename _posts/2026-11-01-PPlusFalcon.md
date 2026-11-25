---
layout: post
title: "P+ Falcon: A Character Mod for Rivals of Aether 2"
date: 2026-11-01
project: true
excerpt: "Porting a fighter between two game engines with AI coding agents, checked frame by frame against the original"
tag:
- AI Agents
- Python
- Lua
- Unreal
- Reverse Engineering
comments: false
---

**The mod:** [P+ Falcon on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3729910023)

## The problem
Project+ is a community mod of Super Smash Bros. Brawl. Rivals of Aether 2 is a current platform fighter with mod
support. I wanted Captain Falcon to play in Rivals 2 the way he plays in Project+. The two games share nothing: one
keeps its fighters in binary files made for the Wii, the other is built on Unreal Engine. And "it feels right" is
not something you can test.

## What I built
A conversion pipeline, and the mod that came out of it.

* A Python decoder for Brawl's binary fighter files, and converters that turn each move into Rivals 2 attack data:
  hitboxes, timing, knockback, effects and sounds.
* The character's behaviour in Lua, with Blender and Unreal editor scripts to carry over the model and animations.
* Checks against the original game: traces from the Dolphin emulator and scripted tests inside the Unreal mod kit,
  compared move by move.

## Decisions
* **Ground truth first.** Every move is measured in the original game before it is converted, so "close enough" is a
  number and not an opinion.
* **Documentation as the agents' memory.** I built this with AI coding agents. They work from a written knowledge
  base in the repository (engine facts, known pitfalls, notes per character), so what one session learns is there
  for the next.
* **Tests the agents cannot talk their way past.** Golden-file and parity tests run in a pre-commit hook. The decoder
  matches a reference implementation line for line on its test moves, and 395 of 398 converter cases agree across
  three code paths. The three that do not are documented.

## Results
* Published on the Steam Workshop, with 2,400+ subscribers.
