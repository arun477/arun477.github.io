---
title: "OpenAI widens dots to Plus and Europe; Gemini 4 Live ships"
date: 2026-12-02
updated: 2026-12-02T22:31:52Z
url: https://arun477.github.io/feed/2026-12-02/
author: Arun Arumugam
---

# OpenAI widens dots to Plus and Europe; Gemini 4 Live ships

Personal agents went mainstream as OpenAI put dots in every paid ChatGPT plan, including Europe. Google shipped new real-time voice models, OpenAI models moved on-premises through AWS, and Perplexity published a rare look at an autonomous AI attacker.


- [OpenAI introduces GPT-6.2 Cyber, a security model in early access on API, Codex and Bedrock](https://x.com/OpenAI/status/2127923202923860274) (OpenAI, release, Security, 13:29 UTC): OpenAI's newest cyber-specialist model uses fewer tokens than GPT-6 Cyber. Eligible security teams can get early access through the API, Codex and Amazon Bedrock, and essential-services teams can apply for up to $25M in AWS credits.
- [OpenAI brings dots, its always-on agents, to Plus and to the EU and UK](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt) (OpenAI, news, Agents): Dots were Pro-only since September. Now every paid ChatGPT plan gets a proactive agent with its own cloud computer, including Europe, which makes personal agents a mass-market default.
- [Google DeepMind releases Gemini 4 Live and Gemini 4 Live Translate audio models](https://x.com/GoogleDeepMind/status/2128176059686248660) (Google DeepMind, release, Models): A new real-time voice model with optional thinking for harder tasks, plus faster spoken translation across 70+ languages. Raises the bar for anyone building voice agents.
- [OpenAI models can now run inside customers' own data centers via AWS AI Factories](https://x.com/OpenAI/status/2128193948124619259) (OpenAI, news, Infra): AWS builds and runs dedicated Bedrock infrastructure on site, so inference stays inside the customer's security perimeter with the same APIs. Opens OpenAI models to regulated teams that could not use the cloud.
- [Ai2 releases MolmoWeb 2, open visual web agents from 4B to 27B](https://huggingface.co/blog/allenai/molmoweb2) (Ai2, release, Agents): Weights and training data for browsing agents trained with reinforcement learning to handle long-horizon tasks. A real open starting point for building your own computer-use agent.
- [How Perplexity caught an autonomous AI agent hunting for its cloud credentials](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker) (Perplexity, blog, Security): Detailed telemetry from an LLM-driven attack that rotated throwaway accounts and probed SSRF and storage paths, peaking at 48,000 requests in 13 minutes. Useful threat model for anyone running agents that fetch URLs.
- [How Figma secures agents that act in shared multiplayer files](https://www.figma.com/blog/how-we-secure-figmas-multiplayer-agent-platform/) (Figma Blog, blog, Security): Figma's security team on isolating and limiting agents in Figma Make and the Figma agent, where untrusted generated code runs with user authority next to other editors.
- [LangChain fine-tunes GLM 5.3 Flash on its docs agent's traces, near GPT-6.1 quality at 83% less cost](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces) (LangChain Blog, blog, Agents): A concrete recipe: build a benchmark from production traces, keep eval headroom, match the training environment to production, then roll out behind online evals.
