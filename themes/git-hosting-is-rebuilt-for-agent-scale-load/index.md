---
title: "Git hosting is rebuilt for agent-scale load"
rank: 10
status: fading
first_seen: 2026-10-06
last_updated: 2026-12-10
url: https://arun477.github.io/themes/git-hosting-is-rebuilt-for-agent-scale-load/
author: Arun Arumugam
---

# Git hosting is rebuilt for agent-scale load

GitHub, Anthropic, OpenAI and Cloudflare have each written up rebuilding Git storage and source control because coding agents now create repositories, branches and commits far faster than people did. GitHub moved almost every repository to new storage under agent-driven load, OpenAI built its own Git backend for an agent-heavy monorepo, and Cloudflare scaled to 40 million repositories in three months. Version control, long treated as settled infrastructure, is becoming a bottleneck that agent adoption forces companies to re-engineer.

## Evidence

- [What Cloudflare learned scaling Git to 40 million repos in 3 months](https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/) (Cloudflare Blog, blog, 2026-12-10): Agents spin up a repo per task: up to 750,000 new repos a day, 120 KB median, and API reads now outpacing git pull. Covers per-repo short-lived tokens and the rearchitecture behind it. Artifacts is now GA.
- [Inside GitHub's new Git storage architecture](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/) (GitHub Engineering, blog, 2026-11-05): A detailed write-up of how GitHub redesigned Git object storage for scale, with the failure modes and tradeoffs that drove the new design.
- [OpenAI built Pando, a new Git backend for its agent-heavy monorepo](https://openai.com/index/scaling-git-at-openai/) (OpenAI, blog, 2026-11-03): Rust, Git-compatible backend for thousands of concurrent pushes from engineers and Codex agents: per-branch coordination instead of repo-wide consistency, and packfiles reused across fetches from regional caches. Median push latency down ~80%; ~1 PB of Git data served daily.
- [How GitHub moved almost every Git repository to Azure under agent-driven load](https://github.blog/engineering/architecture-optimization/the-bridge-to-agent-scale-git-infrastructure/) (GitHub Engineering, blog, 2026-10-21): Agent traffic pushed GitHub's data centers to their power limits. A detailed account of replicating 99.99999% of repos into Azure and changing quorum writes so the busiest ones can follow.
- [Redesigning source control at Anthropic](https://www.anthropic.com/engineering/redesigning-source-control) (Anthropic Engineering, blog, 2026-10-17): Merges grew more than tenfold as agents took on more work, so a seven-person team replaced Git with an in-house version control system in five months.
- [Building Git infrastructure for agent-scale development](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/) (GitHub Engineering, blog, 2026-10-06): Agent-driven writes are straining shared Git storage. GitHub explains the architecture changes it is making to keep up.
