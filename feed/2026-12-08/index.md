---
title: "Nano Banana 3, Copilot Fusion GA, agents send 79% of tokens"
date: 2026-12-08
updated: 2026-12-08T00:00:00Z
url: https://arun477.github.io/feed/2026-12-08/
author: Arun Arumugam
---

# Nano Banana 3, Copilot Fusion GA, agents send 79% of tokens

Google shipped its most precise image model and GitHub made per-turn model routing generally available for its coding agent. OpenAI showed Codex mapping how far a .NET flaw reached, Cloudflare will share site signals with AI crawlers by default, and OpenRouter data shows agents now send most tokens.


- [Google DeepMind releases Nano Banana 3 with object-level image editing](https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/) (Google DeepMind, release, Models): Edits isolate single objects, keep characters consistent over many turns and export transparent backgrounds. It is in the API and on gateways like Vercel and Runway on day one, and free in the Gemini app.
- [Copilot Fusion leaves preview and tops an independent coding-agent index](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) (GitHub Blog, release, Agents): Fusion picks the models and reasoning effort for each agent turn. GitHub reports it tops the Artificial Analysis Coding Agent Index at about a third of the cost per task of Claude Code on Opus 5.5, and the post explains how the routing works.
- [OpenAI used Codex to trace a .NET flaw into Exchange and SharePoint before Microsoft patched it](https://openai.com/index/vulnerability-response-with-ai) (OpenAI, news, Security): Searchlight Cyber found the .NET bug with Codex and Daybreak models, and OpenAI then mapped which Microsoft products it exposed. It shows AI being used on the patching side as well as for finding bugs. Apply the Microsoft fix if you run .NET Framework on Windows.
- [Cloudflare will share site insights with search and AI crawlers by default from January 15](https://blog.cloudflare.com/ai-discovery/) (Cloudflare, news, Policy): A new setting, on by default for every Cloudflare site on every plan, shares page signals with search and AI services so they can find and recrawl pages. If you do not want it, turn it off in the dashboard before January 15, 2027.
- [OpenRouter's 2026 data: agents now send 79% of tokens](https://stripe.com/blog/analyzing-quadrillions-of-tokens-processed-on-openrouter-2026) (Stripe, blog, Agents): The report covers 3.13 quadrillion tokens across 209 billion requests. Agentic API keys went from 19% of tokens to 79% in a year, and it also tracks blended price drops and which models handle which tasks. Real usage data on the agent shift.
