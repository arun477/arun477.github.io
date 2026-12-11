---
title: "Companies hand whole operational jobs to agents"
rank: 10
status: rising
first_seen: 2026-11-17
last_updated: 2026-12-07
url: https://arun477.github.io/themes/companies-hand-whole-operational-jobs-to-agents/
author: Arun Arumugam
---

# Companies hand whole operational jobs to agents

Companies are reporting agents that own entire job functions, not just assist: Perplexity says agents now do nearly all of its security operations work, Meta's agents handle 60% of porting ranking-model improvements across its ads fleet and an orchestration agent tunes its inference fleet, and SpaceXSI runs five Grok Bots that each own an accounting job. Anthropic moved its Messages API from Python to Rust with Claude agents checking parity on live traffic. The case studies now come with numbers, and the recurring pattern is domain experts encoding their know-how so agents can run the work end to end.

## Evidence

- [Perplexity says agents now do nearly all its security operations work](https://www.perplexity.ai/hub/blog/how-perplexity-defends-at-machine-speed) (Perplexity, blog, 2026-12-07): How it uses agents to triage alerts, patch vulnerabilities and contain threats, with human approval required for consequential actions like quarantining a laptop.
- [How Meta's ads team uses an orchestration agent to optimize its inference fleet](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/) (Engineering at Meta, blog, 2026-12-07): Its agent delivered about two-thirds of a capacity-efficiency target in four months. The key lesson: agents find savings faster than teams can prove them safe, so validation is now the bottleneck.
- [How Anthropic moved its Messages API from Python to Rust with Claude agents verifying parity on live traffic](https://www.anthropic.com/research/migrating-api-to-rust) (Anthropic Research, blog, 2026-11-25): Production Python served as the verifier: diffs on real traffic were dispatched to Claude agents to fix. Result: about 70% less CPU per request and 20% faster median time to first token, with no downtime.
- [Meta: agents now do 60% of porting ranking-model improvements across its ads fleet](https://engineering.fb.com/2026/11/18/ml-applications/ai-agents-to-scale-ml-innovations-across-ads-ranking-models/) (Meta Engineering, blog, 2026-11-18): Meta describes how agents adapt proven techniques to many differently built ads models, with 3x engineer productivity, a median 4x cut in training compute and an estimated $45M+ in compute savings this year.
- [How SpaceXSI runs five Grok Bots that each own an accounting job end to end](https://x.ai/news/grok-bot-accounting) (xAI, blog, 2026-11-17): A concrete playbook for agents owning business processes: structured internal apps, a read-only operating manual per bot, approval gates for refunds, and a three-week onboarding. Invoicing went from about 24 hours to minutes.
