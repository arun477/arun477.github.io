---
title: "GPT-Live-1.2, Gemini Helium, Muse Glimmer 1.5, and FlashProve"
date: 2026-12-18
updated: 2026-12-18T22:32:15Z
url: https://arun477.github.io/feed/2026-12-18/
author: Arun Arumugam
---

# GPT-Live-1.2, Gemini Helium, Muse Glimmer 1.5, and FlashProve

Major model drops from OpenAI (full-duplex video GPT-Live-1.2), Google DeepMind (Gemini Helium), and Meta (30B Apache 2.0 Muse Glimmer 1.5), plus Anthropic's 30x faster FlashProve, Grok Build macOS VMs, and five engineering deep-dives.


- [OpenAI launches GPT-Live-1.2 with full-duplex live video](https://openai.com/index/introducing-gpt-live-1-2) (OpenAI, release, Models): Voice model that listens, speaks, and sees live video or phone screens at once; rolling out across ChatGPT, Codex, and the API for multimodal voice agents.
- [Google DeepMind releases Gemini Helium for fast, high-volume workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) (Google DeepMind, release, Models): Uses over 40% fewer output tokens than Gemini Hydrogen and cuts live coding costs up to 30%; now the default model for the Gemini agent and live in Gemini API and AI Studio.
- [Meta releases Muse Glimmer 1.5, a 30B Apache 2.0 local agentic model](https://research.meta.ai/blog/muse-glimmer-1-5) (Meta AI, release, Open source): Retrained 30B dense multimodal model built for local Mac and PC coding agents with fewer tool calls; ships under Apache 2.0 with muse-inference, llama.cpp, vLLM, and SGLang support.
- [Anthropic updates FlashProve for 30x faster provable inference](https://www.anthropic.com/research/progress-on-flashprove) (Anthropic, paper, Security): Cryptographic proof prototype for verifying that a provider ran the promised model is up to 30x more efficient, can prove safeguards were applied, and keeps model architecture private.
- [Grok Build adds macOS VMs and Linux nested virtualization for mobile Cloud Agents](https://grok.com/news/grok-build-adds-mac-vms) (Grok Build, release, Agents): Cloud Agents can now build and test iOS apps in Xcode and the Simulator on macOS VMs (beta) or run Android emulators on Linux, attaching Simulator recordings to pull requests.
- [Grok Bot adds Apple CarPlay support](https://x.com/bot/status/2133975379274551591) (Grok Bot, release, Agents): Brings Grok Bot's personal AI agent directly into Apple CarPlay for hands-free voice assistance while driving.
- [OpenAI measures human oversight in agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research) (OpenAI, paper, Research): Empirical study of how OpenAI researchers oversee coding and research agents, which high-impact decisions agents make, and where human understanding breaks down at scale.
- [Google Research shares mathematical proof discoveries with Cogentic and Gemini](https://research.google/blog/mathematical-proof-discovery-with-gemini/) (Google Research, paper, Research): Reports milestones on open problems across number theory, combinatorics, game theory, and complexity using Cogentic, a multi-agent system built on Gemini 4 models.
- [How OpenAI built Intelligent UI in ChatGPT](https://openai.com/index/how-we-built-intelligent-ui) (OpenAI, blog, Agents): Engineering deep-dive on ChatGPT's response system that streams custom interactive UI blocks per answer while keeping the latency and native feel of plain chat.
- [Qwen4 harness adapters: one LoRA for agentic coding across reasoning levels](https://huggingface.co/blog/qwen4-harness-adapters) (Hugging Face, blog, Agents): RL-trained LoRA adapter for Qwen4-35B-A3B inside an agent harness uses 21% fewer output tokens on SWE-bench Pro Hard at high effort while matching the base model's 69.3% solve rate.
- [LangChain: rebuilding a CLI for coding agents cuts debugging tokens 30–78%](https://www.langchain.com/blog/building-a-cli-for-coding-agents) (LangChain, blog, Agents, 13:37 UTC): With coding agents driving most LangSmith CLI traffic (up nearly 4x in five weeks), adding actionable errors that name the fix and single-call compound commands cut benchmark token use by 30–78%.
- [Ramp cuts AI reporting query latency 6x by replacing LLMs with decision models](https://builders.ramp.com/post/decision-models-for-reporting) (Ramp Engineering, blog, Infra, 13:37 UTC): Using a decision model to pick datasets, fields, and filters and assembling queries in code dropped median latency from 18s to 3s across AskRamp and Ramp's MCP integrations.
- [Observing BGP during the RIPE NCC RPKI trust anchor outage](https://blog.cloudflare.com/bgp-during-rpki-outage/) (Cloudflare, blog, Infra): Cloudflare and RIPE NCC measure how global BGP routing reacted to the Nov 18 RPKI trust anchor renewal failure and detail validator diversity mitigations.
