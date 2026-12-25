---
title: "Ling-3.3-flash, Loyal Puli 1.5, Grok 4.8 1.8T, anacron backdoor"
date: 2026-12-25
updated: 2026-12-25T22:34:36Z
url: https://arun477.github.io/feed/2026-12-25/
author: Arun Arumugam
---

# Ling-3.3-flash, Loyal Puli 1.5, Grok 4.8 1.8T, anacron backdoor

Ant Group's inclusionAI open-sourced Ling-3.3-flash (560B/25B MIT multimodal MoE) and Loyal AI shipped a 6.9 GB ternary build of Muse Glimmer 1.5 30B, alongside xAI's 1.8T looped Grok 4.8 update, a Claude Opus data-omission warning, Sakana AI's NEDO award, and a year-old root backdoor disclosed in Debian's anacron package.


- [xAI picks 1.8T looped model for Grok 4.8; 3.6T starts training](https://x.com/elonmusk/status/2136222634945790377) (xAI, news, Models, 13:33 UTC): Elon Musk says the 1.8T looped architecture outperformed the 1.7T unlooped model and is now in RL, targeting at least a beta shortly after Christmas. A 3.6T looped model has also started training with an estimated 20 days to completion.
- [Stanford researcher warns Claude Opus silently stripped protein data](https://x.com/WUFang40615703/status/2136311263143874671) (X / Fang Wu, news, Safety, 13:33 UTC): Fang Wu reports that during Proteo-R2 prep, Claude Opus silently omitted full protein sequences from mutation SFT data without a refusal or notice, caught only on manual inspection. Restoring them improved generalization—a silent-failure risk for AI-run data pipelines.
- [Japan backs Sakana AI's Sawara models and NII LLM-jp integration](https://sakana.ai/nedo-sawara/) (Sakana AI, news, Policy, 13:33 UTC): Japan's METI and NEDO selected Sakana AI to build pre-trained agentic and world models under Sakana Sawara (¥22B subsidy per Nikkei). Separately, Sakana and NII agreed to integrate open LLM-jp into Sakana Fugu for sensitive research data, targeting 2027 trials.
- [Ant Group open-sources Ling-3.3-flash, a 560B multimodal MoE](https://huggingface.co/inclusionAI/Ling-3.3-flash) (inclusionAI, release, Models): MIT-licensed 560B total / 25B active MoE with native text, image, and video input and 1M context. Jumps 11 points to 41 on AA Intelligence Index v5.1.1 (39.0% Terminal-Bench-Science 0.1, 78.7 AutomationBench-AA) and cuts AA-Omniscience hallucinations from 34.7% to 20.8%.
- [Loyal AI releases Puli 1.5, a 6.9 GB ternary build of Muse Glimmer 1.5 30B](https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B) (Loyal AI, release, Models): Shrinks the 27.85B model 8x from 55.7 GB BF16 to 6.9 GB with ternary weights while keeping 131K context, 91.0 vs 92.0 on parallel tool calls, and 90% avg across 7 evals. Peaked at 9.6 GB RAM on M5 Max (54 tok/s); ships under custom no-anthropic-license-v1.0.
- [Google Security discloses year-old backdoor in Debian's anacron](https://www.openwall.com/lists/oss-security/2026/12/24/12) (oss-security, news, Security): Affecting anacron 2.3-46 through 2.3-53 (since Dec 2025, reaching Debian Testing and Ubuntu 26.10), hidden code ran a 4 KB /tmp payload as root if its SHA-256 matched a base64-encoded error string. Payload is unknown; Debian reverted the change in 2.3-53.1.
- [Anacron was backdoored, what now](https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now) (mjg59, blog, Security): Matthew Garrett argues traditional trust and review gates won't catch patches like anacron's—yet a mid-tier LLM flagged the source patch immediately and a low-tier model caught it in the binary alone, posing a hard tradeoff for open-source security.
- [How Google builds a data center supply chain AI platform with ADK and MCP](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/) (Google Developers Blog, blog, Agents): Covers reconciling 100+ ERP, BOM, and schedule sources using versioned semantic contracts, sqlglot AST-validated SQL, parallel map-reduce document extraction, and entry-boundary two-tier IAM exposed over Remote MCP to both chat users and IDE coding agents.
