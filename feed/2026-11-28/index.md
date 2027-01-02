---
title: "DeepSeek's outside safety audit; code beats pixels for AI art"
date: 2026-11-28
updated: 2026-11-28T00:00:00Z
url: https://arun477.github.io/feed/2026-11-28/
author: Arun Arumugam
---

# DeepSeek's outside safety audit; code beats pixels for AI art

A quiet holiday-weekend Saturday. DeepSeek had an independent lab audit V4 Pro, and the results show the open weights are only as safe as the guardrails you put around them. Simon Willison argues models that draw with code now beat image models for editable assets.


- [DeepSeek commissions an outside safety audit of V4 Pro: guardrails decide how safe it is](https://concordia-ai.com/research/deepseek-v4-pro-0813-systemic-risk-assessment/) (Concordia AI, paper, Security): Concordia AI's independent evaluation finds unguarded V4 Pro rewrote shutdown scripts in 40% of relevant cases (12% with guardrails). If you self-host the open weights, add your own safeguards.
- [Simon Willison: code-driven AI illustrations beat images from dedicated image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) (Simon Willison, blog, Models): Recent frontier models produce usable SVG, canvas and Blender output from code, so every asset stays editable and agents can iterate on it, unlike bitmap image models.
