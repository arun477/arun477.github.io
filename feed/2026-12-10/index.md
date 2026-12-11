---
title: "Claude Duet opens to all paid plans; GitHub's breach postmortem"
date: 2026-12-10
updated: 2026-12-10T22:30:58Z
url: https://arun477.github.io/feed/2026-12-10/
author: Arun Arumugam
---

# Claude Duet opens to all paid plans; GitHub's breach postmortem

Anthropic's proactive agent leaves preview for paid plans worldwide, GitHub details how a poisoned VS Code extension led to its May breach, and DeepMind and OpenAI both push AI further into lab science.


- [Claude Duet leaves research preview and opens to Pro, Max, Ultra and Team plans](https://x.com/claudeai/status/2131090969177334183) (Claude, news, Agents): Anthropic's proactive agent, which watches connected email and calendar and picks up tasks unasked, is now available in 150+ countries with no waitlist. Proactive personal agents are now a mainstream paid tier, not a beta.
- [GitHub's May breach postmortem: a malicious Nx Console update stole an employee token](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/) (GitHub Blog, news, Security): An auto-updated VS Code extension leaked a GitHub CLI token, leading to 4,300 internal repos copied and Actions secrets pulled. A concrete case for pinning editor extensions and scoping developer tokens.
- [Google DeepMind introduces AlphaFold Kinome for cell signalling](https://x.com/GoogleDeepMind/status/2131026645905551768) (Google DeepMind, news, Research): After mapping 200M+ protein structures, AlphaFold moves to predicting how kinases pass signals inside cells, which DeepMind frames as a step toward a virtual cell model.
- [GPT-6.2 Astra turns raw cryo-EM images into protein maps in hours](https://x.com/OpenAI/status/2131129311134650805) (OpenAI, news, Research): Astra wrote its own analysis software for work that usually takes weeks. OpenAI and Ligo Biosciences also released CryoAnalysisBench, 100 tasks to measure how well AI handles microscope-to-structure work.
- [OpenCode now officially supports Google AI Ultra plans](https://x.com/opencode/status/2130794494970769689) (OpenCode, news, Agents, 13:31 UTC): Google AI Ultra subscribers can use their plan's Gemini models inside the open-source OpenCode agent, a sanctioned route for a consumer subscription in a third-party coding harness.
- [Qwen-SVG writes images, video and audio as code](https://x.com/Alibaba_Qwen/status/2130971078004724007) (Qwen, paper, Models, 13:31 UTC): Qwen's research model outputs SVG for shapes, text and motion, and cosine coefficients for sound, so its generations are readable and editable rather than opaque pixels. A paper and homepage are out.
- [What Cloudflare learned scaling Git to 40 million repos in 3 months](https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/) (Cloudflare Blog, blog, Infra): Agents spin up a repo per task: up to 750,000 new repos a day, 120 KB median, and API reads now outpacing git pull. Covers per-repo short-lived tokens and the rearchitecture behind it. Artifacts is now GA.
- [Hugging Face releases recall-eval for coding-agent memory tools](https://huggingface.co/blog/recall-eval) (Hugging Face, blog, Agents): 676 questions over real Claude Code, Codex, Cursor and pi transcripts, with a scorer and baseline. Fills the gap LongMemEval leaves, since agent sessions are mostly tool calls, not chat.
