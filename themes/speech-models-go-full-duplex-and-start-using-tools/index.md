---
title: "Speech models go full-duplex and start using tools"
rank: 10
status: rising
first_seen: 2026-10-20
last_updated: 2026-12-02
url: https://arun477.github.io/themes/speech-models-go-full-duplex-and-start-using-tools/
author: Arun Arumugam
---

# Speech models go full-duplex and start using tools

Speech models are dropping the turn-taking pipeline of separate recognition, text model and voice. Mistral shipped Voxtral 3 with a voice agent SDK, Block released Dessa, a full-duplex model trained only on audio, and Qwen-Audio-3.1-Live listens, talks and calls tools at the same time. Voice agents that can be interrupted and act mid-conversation are becoming an off-the-shelf model capability rather than custom engineering.

## Evidence

- [Google DeepMind releases Gemini 4 Live and Gemini 4 Live Translate audio models](https://x.com/GoogleDeepMind/status/2128176059686248660) (Google DeepMind, release, 2026-12-02): A new real-time voice model with optional thinking for harder tasks, plus faster spoken translation across 70+ languages. Raises the bar for anyone building voice agents.
- [Qwen-Audio-3.1-Live: full-duplex speech model that runs tools while it talks](https://www.qwencloud.com/models/qwen-audio-3.1-live?region=ap-southeast-1) (Qwen, release, 2026-11-30): It handles barge-ins and keeps reasoning and tool calls going mid-conversation, and can sit in front of your own backend model or agent. API only for now.
- [Block releases Dessa, a full-duplex speech model trained only on audio](https://block.xyz/dessa) (Block, release, 2026-10-25): Dessa listens and talks at the same time and learned from human conversation audio with no text at all. It runs locally on an M4 Max MacBook, a real alternative to text-pipeline voice agents. Research preview only.
- [Mistral releases Voxtral 3 speech models and a voice agent SDK](https://mistral.ai/news/voxtral-3/) (Mistral AI, release, 2026-10-20): New speech-to-text and text-to-speech models plus an SDK that streams listening, reasoning, tool calls and speech in one real-time pipeline in 50+ languages, on Mistral's EU API or self-hosted.
