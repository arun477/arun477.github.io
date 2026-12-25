---
title: "Big platforms build their own inference stacks"
rank: 11
status: steady
first_seen: 2026-10-16
last_updated: 2026-12-23
url: https://arun477.github.io/themes/big-platforms-build-their-own-inference-stacks/
author: Arun Arumugam
---

# Big platforms build their own inference stacks

Cloudflare, Netflix, Meta, and Spotify continue writing up how they run models in production with custom engines, compilers, and serving paths instead of off-the-shelf defaults. In its latest update, Cloudflare disaggregated tokenization, vision encoding, prefill, and decode for DeepSeek-V4.1-Flash-1214, cutting p95 time to first token by 51.9% (10.31s to 4.96s), lifting prompt throughput 24.2%, and skipping 92.36% of multimodal encodings via prefix caching. The common thread across these operators is squeezing more throughput and lower latency out of each GPU through custom batching, kernels, and disaggregated stages. As model calls move into every request path, owning the serving layer remains a durable cost and latency edge.

## Evidence

- [Scaling open-weight multimodal LLMs with TEPD disaggregation](https://blog.cloudflare.com/tepd-disaggregation/) (Cloudflare Blog, blog, 2026-12-23): Cloudflare separates tokenization, vision encoding, prefill, and decode for DeepSeek-V4.1-Flash-1214. In production, p95 TTFT fell 51.9% (10.31s to 4.96s), prompt throughput rose 24.2%, and prefix caching skipped 92.36% of multimodal encodings.
- [Open-sourcing Infire: lessons from building an inference engine in Rust](https://blog.cloudflare.com/open-sourcing-infire/) (Cloudflare, blog, 2026-12-11): Cloudflare open-sources its LLM inference engine and explains what owning batching, memory use and CUDA kernels taught it about getting more throughput per GPU.
- [Netflix moves model inference out of process, from classical ML to LLMs](https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1) (Netflix Tech Blog, blog, 2026-12-11): How a platform serving about 1M requests per second moved inference out of the JVM onto Triton and the Open Inference Protocol, what that cost, and how one path now serves classical ML, deep learning and LLMs.
- [Meta's Intelligent Delivery: making every unit of ads compute count](https://engineering.fb.com/2026/11/11/ml-applications/intelligent-delivery-serve-better-ads/) (Meta Engineering, blog, 2026-11-11): Meta's system predicts the marginal value of compute per ad request and shifts serving resources to match, adding about 10% ranking performance. Now uses agents to detect and respond to system shifts.
- [How Meta built TLX, a warp-level extension to Triton for Blackwell and Hopper](https://engineering.fb.com/2026/11/10/open-source/tlx-a-hardware-native-gpu-compiler-for-production-ml/) (Engineering at Meta, blog, 2026-11-10): Meta explains why neither CUDA nor Triton fit modern GPUs and how explicit warp-group orchestration got 20-25% MFU on ads training, up to 2/3 lower RecSys inference latency, and runs MoE pretraining kernels in production.
- [Meta Andromeda: ads retrieval at over a billion ads per second on one GPU server](https://engineering.fb.com/2026/10/28/ml-applications/meta-andromeda-next-gen-ads-retrieval-gpu-co-design/) (Meta Engineering, blog, 2026-10-28): A detailed case of model-system co-design: a mixture-of-experts retrieval model with about 300x fewer FLOPs, one fused GPU kernel, and index matching moved onto the GPU to cut network traffic about 100x.
- [Advancing generative recommendation inference with NVIDIA TensorRT-LLM](https://engineering.atspotify.com/2026/10/advancing-generative-recommendation-inference-our-collaboration-with-nvidia-on-tensorrt-llm/) (Spotify Engineering, blog, 2026-10-16): How Spotify serves LLM-style generative recommenders in production with TensorRT-LLM. Inference optimization beyond chatbots.
