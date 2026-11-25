---
layout: post
title: "Reddit Sentiment Analysis with a Scorer Comparison"
date: 2026-08-08
project: true
excerpt: "Tracking a game community's mood over time, and comparing a rule-based scorer, an LLM and a local transformer on the same sample"
github: CVaranese/rivals-reddit-analysis
tag:
- Python
- LLM
- Anthropic API
- SQLite
- Streamlit
comments: false
---

## The problem
How does a game's community react to balance patches, characters and skins over time? The easy way to score
sentiment is a rule-based tool. Before trusting its numbers, I wanted to know how far it sits from scorers that read
more like a person does.

## What I built
* A pipeline that collects posts and comments from the game's subreddit into SQLite, scores their sentiment and tags
  them by topic and character.
* A Streamlit dashboard that shows sentiment by topic over time.
* A comparison of three scorers on the same sample: VADER (rule-based), an LLM through the Anthropic API, and a
  local transformer classifier. Scripts report the agreement rate, the correlation between scores and the largest
  disagreements.

## Decisions
* **Compare before choosing.** The model is picked by measurement on the project's own data, with cost and speed
  counted alongside quality.
* **Write down why.** The repository keeps the reasoning for each scorer that was tried, and what was found.

Built with AI coding agents.
