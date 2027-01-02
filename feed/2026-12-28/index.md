---
title: "Codex builds iPhone apps; Gemini gets crypto guardrails"
date: 2026-12-28
updated: 2026-12-28T00:00:00Z
url: https://arun477.github.io/feed/2026-12-28/
author: Arun Arumugam
---

# Codex builds iPhone apps; Gemini gets crypto guardrails

Codex Cloud ships native iOS apps from a phone, DeepMind restricts Gemini on cryptanalysis, the AI chip export bill becomes law, plus Netflix, GitHub and Armin Ronacher on real engineering.


- [Codex Cloud can now build and live-preview iPhone apps, no Xcode needed](https://x.com/OpenAIDevs/status/2137619257206976604) (OpenAI Developers, release, agents): OpenAI's Codex Cloud now builds iOS apps from a prompt on desktop or phone, with a live preview beside the chat to iterate on, and no local Xcode setup. A coding agent that ships native mobile apps end to end from a phone.
- [Google DeepMind adds safeguards that stop Gemini helping break widely used cryptography](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) (Google DeepMind, news, safety): Following a Dec 2 NSA/CISA advisory on AI-accelerated cryptanalysis, Google is rolling out guardrails on its latest Gemini models against attacking widely used crypto schemes. Defensive work like porting code to post-quantum crypto stays allowed.
- [AI chip export bill becomes law without Trump's signature](https://www.cnn.com/2026/12/27/politics/trump-ai-chip-bill) (CNN, news, policy): New since Congress passed it: Trump said on Truth Social he will let the AI chip export bill take effect without signing it, and Beijing has vowed countermeasures. Curbs on China's access to advanced AI chips are now set to become law.
- [From Nine Hours to One: Rethinking How Netflix Runs Machine Learning on its Catalog](https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4) (Netflix Tech Blog, blog): Netflix measured that only 39% of its nine-hour median ML pipeline time was compute; the rest was waiting. Rebuilding around skipping done work, not queuing for unused GPUs and per-PR isolated environments made it 9x faster with the same models.
- [Re-architecting GitHub's DNS: building a simpler, more resilient stack](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/) (GitHub Engineering, blog): GitHub collapsed a three-system DNS chain (Unbound, NSD, PowerDNS) into a PowerDNS-based stack, Excelsior, where each host answers from local records. The post covers the trade-offs and how they validated it against real production queries before cutover.
- [Endings and Beginnings](https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/) (Armin Ronacher, blog): Armin Ronacher looks back on 2026: he began the year thinking models had peaked for software engineering and ends it convinced the shift is profound, with humans no longer the main bottleneck. A candid practitioner's view of where agentic coding moved this year.
