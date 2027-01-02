---
title: "Agent teams at Anthropic, Sakana's open coding agent, AI exploits"
date: 2026-12-15
updated: 2026-12-15T00:00:00Z
url: https://arun477.github.io/feed/2026-12-15/
author: Arun Arumugam
---

# Agent teams at Anthropic, Sakana's open coding agent, AI exploits

Anthropic published hard numbers on agent teams doing its research, Sakana open-sourced a coding agent built with its own model, and OpenAI showed a model adapting a live exploit. Netflix and GitHub posted practical write-ups on securing and measuring agents.


- [Anthropic shares eight months of data on agent teams doing its research](https://www.anthropic.com/institute/scaling-agents) (Anthropic Institute, news, Agents): Agent hours worked at Anthropic rose about 500-fold since late 2025, and a median researcher now runs up to 10 agents at once. Rare first-hand evidence of how agent teams change real R&D work.
- [Sakana AI open-sources Sakana Code, a coding agent tuned with its Fugu Max v2 model](https://sakana.ai/sakana-code-release/) (Sakana AI, release, Agents): An Apache 2.0 coding agent (CLI and macOS app) built alongside its orchestration model, priced at $1/$4.5 per 1M tokens. A real open alternative to closed harnesses, built on the idea that harness and model should evolve together.
- [OpenAI shows GPT-6 Cyber adapting a live heap exploit as it runs](https://openai.com/index/dynamic-weird-machine-programming) (OpenAI, paper, Security): The model reliably got code execution on an NGINX test server under load where the fixed exploit failed. Bugs once judged too hard to exploit may now be practical, so defenders should rethink how they rank fixes.
- [Google DeepMind releases Gemini Decision 2, a faster multimodal scoring model](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/) (Google DeepMind, release, Models): It scores text, images, audio, video and PDFs in milliseconds with no output-token fees, at $0.10 per 1M input tokens, and leads the Artificial Analysis Decision Index. Useful for classifiers, routers and evals inside agent pipelines.
- [OpenAI sets out limits human understanding should place on AI capabilities](https://openai.com/index/preserving-human-understanding) (OpenAI, news, Policy): Its alignment lead argues that handing decisions to models can turn into dependence, and lists steps OpenAI is taking to keep people able to understand and oversee what AI does. A lab position that may shape product and policy choices.
- [How Netflix sandboxed AI agents without slowing developers down](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7) (Netflix Tech Blog, blog, Security): Netflix lets developers pick any harness and model, so it built isolation, observation and control that work for every harness rather than one. A practical blueprint for containing agents that inherit developer trust.
- [How Netflix captures what its GenAI gateway sends to models and tools](https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a) (Netflix Tech Blog, blog, Infra): Turning gateway traffic into analytical records means handling large multimodal bodies, long streaming responses and many provider formats without slowing requests. Directly relevant to anyone running an AI gateway.
- [GitHub measures the energy use of coding agents on Terminal-Bench](https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/) (GitHub Blog, blog, Agents): With Microsoft's AI for Good Lab, GitHub estimated Copilot Fusion used 41% less energy per attempt than the runner-up, and explains the method. One of few public attempts to measure what agent runs actually cost in energy.
- [How Figma grew from a site builder into a full-stack code platform](https://www.figma.com/blog/how-we-brought-code-to-the-figma-platform/) (Figma Blog, blog, Infra): Figma's engineers explain the infrastructure built over two years to run code on the canvas, and why Sites is being folded into Figma Make. A good look at the platform work behind AI app builders.
