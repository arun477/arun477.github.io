---
title: "Thinking Machines opens a base model; NSPM-19 targets AI cyberattacks"
date: 2026-12-12
updated: 2026-12-12T00:00:00Z
url: https://arun477.github.io/feed/2026-12-12/
author: Arun Arumugam
---

# Thinking Machines opens a base model; NSPM-19 targets AI cyberattacks

A quiet weekend day. Thinking Machines released the pretrained base behind Inkling 2 Mini for alignment research, and the White House ordered agencies to harden systems against AI-enabled attacks. Two engineering reads on evaluating and coordinating agents.


- [Thinking Machines releases Inkling 2 Mini Base with open weights](https://thinkingmachines.ai/news/inkling-2-mini-base/) (Thinking Machines, release, Models): The pretrained checkpoint behind Inkling 2 Mini, before any SFT or RL. Gives researchers a small, capable base model to study how post-training shapes model character and alignment; on Hugging Face and Tinker.
- [White House NSPM-19 orders agencies to harden systems against AI-enabled cyberattacks](https://www.whitehouse.gov/presidential-actions/2026/12/national-security-presidential-memorandum-nspm-19/) (The White House, news, Policy): Signed December 11 after AI-driven attacks knocked state unemployment systems offline. Agencies must inventory internet-facing systems, assess risk and replace outdated tech on fixed deadlines, using advanced models for defense.
- [How Expedia Group evaluates every agent with one lifecycle, from PR gate to production](https://www.langchain.com/blog/evaluation-of-agentic-products-powered-by-langsmith-at-expedia-group) (LangChain, blog, Agents): Evaluators are plain functions that run locally, in CI on every pull request and on sampled production traffic. LLM judges label, code does the counting, so offline and online scores stay comparable.
- [When does it help to let an agent swarm talk? Hugging Face measures it](https://huggingface.co/blog/training-swarms-part-2) (Hugging Face, blog, Agents): At the same token budget, four small agents sharing a facts-only message board beat independent voting on HiddenBench by about 18 points, even when every agent saw the same clues. A useful baseline for multi-agent designs.
