---
title: "Amazon ships Ergo, a 1.1T open-weights coding model"
date: 2026-12-01
updated: 2026-12-01T22:34:29Z
url: https://arun477.github.io/feed/2026-12-01/
author: Arun Arumugam
---

# Amazon ships Ergo, a 1.1T open-weights coding model

Amazon enters open weights with a trillion-parameter model for coding agents. DeepMind opens a drug-response model that held up in the lab, Google loosens Antigravity's terms, and two posts show how ensembles and harness work beat bigger models.


- **Spike.** [Amazon releases Ergo, a 1.1T-parameter open-weights model for coding and agents](https://x.com/awscloud/status/2127853202699661765) (AWS, release, Models, 22:34 UTC): A mixture-of-experts model with 55B active parameters that you can fine-tune, run on your own hardware or on Bedrock, and ship commercially. Amazon is now a serious open-weights option for agentic coding.
- [Google DeepMind open-sources CellGemma, a model that predicts how cells react to drugs](https://x.com/GoogleDeepMind/status/2127810443485851867) (Google DeepMind, release, Research): Built on Gemma 4 E4B, Apache 2.0, and small enough for one workstation GPU. Drugs it picked from 1M+ simulated screens worked in lab tests, a rare case of model predictions holding up at the bench.
- [Google rewrites Antigravity terms: its harness may now be called from other agents and tools](https://x.com/_mohansolo/status/2127598572006744189) (x.com, news, Agents): After developer pushback, Google says plugging the Antigravity harness into third-party harnesses is allowed, and that a violation only affects Antigravity access, with an appeal, never the wider Google account.
- [Ai2 releases DR Tulu 2, an open 4B deep research agent trained only in simulated search](https://huggingface.co/blog/allenai/dr-tulu2) (Ai2, release, Agents): Long-horizon RL in auto-generated local search environments, no live web and no teacher distillation, gives a new open state of the art on deep research benchmarks at 4B. Code and recipe are on GitHub.
- [Grok Bot agents now start work the moment an event happens](https://x.com/bot/status/2127825509849743636) (x.com, news, Agents): A reply, a paid invoice or a Slack message now triggers the agent directly instead of a scheduled check. Event-driven triggers move personal agents from polling assistants toward always-on workers.
- [Inside GitHub Copilot code review: several small reviewers beat one strong one](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) (GitHub Engineering, blog, Agents): At a fixed price, independent reviewers on complementary models catch more bugs with less noise than a single stronger model. The post shows the math and how findings are merged into one review.
- [IBM: tuning the harness, not the model, took CUGA from 19% to 53% on multihop tasks](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra) (Hugging Face, blog, Agents): Same GPT-OSS-120B, better tool selection, step execution and answer handling. A measured case that harness work closes much of the gap for open-weight agents, with all changes open source.
