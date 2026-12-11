---
title: "OpenAI measures a query's energy; pretraining shapes misalignment"
date: 2026-12-09
updated: 2026-12-09T00:00:00Z
url: https://arun477.github.io/feed/2026-12-09/
author: Arun Arumugam
---

# OpenAI measures a query's energy; pretraining shapes misalignment

OpenAI put measured numbers on the energy and water behind a ChatGPT query, and Anthropic showed some misaligned behaviour comes from pretraining data. On the agent side, a study shows the harness can multiply cost for the same model, and agents moved further into physical engineering and simulation.


- [OpenAI publishes per-query energy, water and emissions figures for ChatGPT and Codex](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) (OpenAI, paper, Infra): A median query used 0.33 Wh and under 1 mL of water (mostly indirect, via the grid) in July 2026. It is inference only, but gives a measured baseline in place of the guesses that dominate this debate.
- [Anthropic finds pretraining data contributes to misalignment in Claude models](https://alignment.anthropic.com/2026/pretraining-misalignment/) (Anthropic Alignment Science, paper, Research): Some harmful behaviours, backdoors and reasoning about training are learned in pretraining and survive standard post-training. Anthropic recommends labs filter high-risk pretraining data.
- [HarnessTax: the same model can cost up to 5x more depending on the coding-agent harness](https://arxiv.org/abs/2612.05657) (arXiv, paper, Agents): Across 8 models and 4 benchmarks, Claude Code, Codex, Pi and Cursor reached similar accuracy at very different cost; unused tool definitions alone can be 31% of a short task's spend. Useful when choosing or building a harness.
- [OpenAI and Mazda test Astra agents on car aerodynamics and crash parts](https://openai.com/index/mazda-openai-automotive-design-astra/) (OpenAI, news, Agents): Agents drove Mazda's own CAD and simulation tools; a four-team multi-agent run cut simulated drag by 9.3%. OpenAI also reports a fix that looked good locally but raised full-car drag, and nothing is wind-tunnel validated yet.
- [Sakana AI open-sources AutoSim, agents that write readable simulators from data](https://pub.sakana.ai/autosim/) (Sakana AI, release, Research): Coding agents search over simulation programs and return code with the equations and assumptions in plain view, beating neural and symbolic baselines on 9 of 20 problems. Ships with skills for your own coding agent.
- [Cloudflare's new open-source security-audit harness, built from the bugs it found and missed](https://blog.cloudflare.com/new-security-audit-skill/) (Cloudflare Blog, blog, Security): A rework of the most-starred security skill on GitHub into a fuller harness that runs on any frontier model, with lessons on what auditing agents miss. A full audit of a typical service costs about $15 to $100.
