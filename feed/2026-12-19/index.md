---
title: "OpenAI kernels on Etched, TinkerBench, and Netflix Semantic IDs"
date: 2026-12-19
updated: 2026-12-19T22:33:51Z
url: https://arun477.github.io/feed/2026-12-19/
author: Arun Arumugam
---

# OpenAI kernels on Etched, TinkerBench, and Netflix Semantic IDs

OpenAI models autonomously wrote and optimized a Kimi-K3 kernel to 97% roofline on unseen Etched silicon in 28 hours. Thinking Machines Lab released TinkerBench for evaluating agentic fine-tuning, and Netflix detailed its Semantic ID architecture for generative recommendations.


- [OpenAI models optimize Kimi-K3 kernel to 97% roofline on Etched silicon](https://openai.com/index/faster-inference-with-etched) (OpenAI, news, Infra, 13:31 UTC): Given only architecture docs for Etched's custom chip, OpenAI models wrote a Kimi-K3 MLA kernel from scratch and hit 97% of roofline in 28 hours, plus boosted already-optimized Kimi-K3 prefill throughput by 14.2%.
- [Generative recommendation at Netflix with Semantic IDs](https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4) (Netflix Tech Blog, blog, Research, 13:31 UTC): Netflix compares autoregressive and multi-token Semantic ID prediction in LLM recommenders, detailing the offline quality and training-cost advantages of autoregressive decoding versus multi-token throughput and cold-start handling.
- [Thinking Machines Lab releases TinkerBench for agentic model fine-tuning](https://thinkingmachines.ai/news/tinkerbench/) (Thinking Machines Lab, release, Agents, 13:33 UTC): A 20-task benchmark (10 public on Hugging Face and Harbor, 10 held-out on Artificial Analysis) measuring how well agents fine-tune models on Tinker, where top agents improve models by 28% at ~1% of frontier inference cost.
- [Google Research introduces Model Specializer for autonomous agentic fine-tuning](https://research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/) (Google Research, blog, Agents): An agentic system that profiles datasets to catch leakage and bad metrics, then routes between SFT and prompt optimization. Across 13 benchmarks it lifted open-weight 4B models by 11.7 points and API models by 7.5 points in under 1.5 hours.
