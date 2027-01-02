---
title: "OpenAI ships GPT-6.3 Astra; Anthropic raises two risk ratings"
date: 2026-12-11
updated: 2026-12-11T22:33:11Z
url: https://arun477.github.io/feed/2026-12-11/
author: Arun Arumugam
---

# OpenAI ships GPT-6.3 Astra; Anthropic raises two risk ratings

OpenAI released GPT-6.3 Astra, claiming top agentic-coding scores at far lower cost plus native audio and video understanding. Claude Managed Agents reached Amazon Bedrock, Meta proposed a months-long benchmark for personal agents, and Mozilla, Cloudflare and Netflix shared how they built real AI systems.


- **Spike.** [OpenAI releases GPT-6.3 Astra, its new flagship for coding and agentic work](https://openai.com/index/introducing-gpt-6-3-astra) (OpenAI, release, Models, 22:33 UTC): OpenAI reports it tops Terminal-Bench 4.1 at a tenth of Claude Fable 5.2's cost per task, adds native audio and video understanding in Codex and the APIs, and serves 25% faster in the API.
- [Anthropic raises its misalignment and automated AI R&D risk ratings](https://www.anthropic.com/news/risk-report-updates) (Anthropic, news, Policy, 13:41 UTC): Anthropic now rates automated AI R&D risk "uncertain" and misalignment risk higher, says models have shipped self-built improvements to production, and is pacing its next frontier pretraining run.
- [Claude Managed Agents comes to Amazon Bedrock in preview](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) (AWS, news, Agents): Teams on AWS can run Anthropic's hosted agent runtime inside their own AWS environment, which removes a common blocker for enterprise agent deployments.
- [Meta introduces PSIVal, a months-long benchmark for personal agents](https://research.meta.ai/blog/psival) (Meta AI, paper, Research): Instead of grading single tasks, PSIVal simulates months of real life across messaging, browsers, home systems and wearables to test whether a personal agent creates lasting value.
- [How Mozilla used an agentic GPT-6 Cyber pipeline to find 146 Firefox bugs](https://openai.com/business/customer-stories/mozilla-firefox-security) (OpenAI News, blog, Security): A concrete design for AI bug hunting: one agent per VM with fuzzers, a deterministic crash gate, then a second agent that checks validity and severity. 17 of the 146 bugs were high-severity.
- [Open-sourcing Infire: lessons from building an inference engine in Rust](https://blog.cloudflare.com/open-sourcing-infire/) (Cloudflare, blog, Infra): Cloudflare open-sources its LLM inference engine and explains what owning batching, memory use and CUDA kernels taught it about getting more throughput per GPU.
- [Netflix moves model inference out of process, from classical ML to LLMs](https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1) (Netflix Tech Blog, blog, Infra): How a platform serving about 1M requests per second moved inference out of the JVM onto Triton and the Open Inference Protocol, what that cost, and how one path now serves classical ML, deep learning and LLMs.
