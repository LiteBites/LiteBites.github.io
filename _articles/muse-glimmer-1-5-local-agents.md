---
layout: article
title: "Muse Glimmer 1.5 Puts a Stronger Agent Model on Local Hardware"
short_title: "Muse Glimmer 1.5"
date: 2026-12-20
type: "Article Bite"
read_time: "4 min read"
source_name: "Meta Superintelligence Labs"
source_url: "https://research.meta.ai/blog/muse-glimmer-1-5"
source_published: 2026-12-18
last_reviewed: 2026-12-20
tags:
  - AI Models
  - Local AI
  - AI Agents
  - Multimodal AI
summary: "Meta's 30B-parameter Muse Glimmer 1.5 pairs stronger reported agent results with 4-bit local checkpoints, but benchmark settings and runtime memory matter as much as the model's headline context length."
additional_sources:
  - name: "Muse Glimmer 1.5 model card"
    url: "https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B"
  - name: "Meta evaluation methodology"
    url: "https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology"
  - name: "Muse Glimmer 1.5 getting-started guide"
    url: "https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md"
  - name: "muse-inference repository"
    url: "https://github.com/meta-models/muse-inference"
---

## The 30B model gets an agent-focused upgrade

A model that can write code on your own machine is appealing; a model that can *finish* a coding task is harder to establish. On [December 18, 2026](https://research.meta.ai/blog/muse-glimmer-1-5), Meta introduced **Muse Glimmer 1.5**, a roughly 29.6-billion-parameter dense model with a vision encoder. It accepts text, images, and video and produces text. It builds on Glimmer 1.0's architecture, and Meta reports much stronger agentic-coding scores. The [model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) also describes shorter reasoning traces, but its Artificial Analysis table reports **more total output tokens per task** for 1.5 than for 1.0 (66.2K versus 26.1K), under different reasoning settings. This is a model release, not an upgrade to every product named Muse.

The [model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) reports **74.1 versus 4.4** for Glimmer 1.5 and 1.0 on DeepSWE v1.1, and **32.1 versus 1.9** on OSWorld v2.1. Those numbers are striking, but they are reported evaluations of particular agent setups, not proof that an arbitrary local coding agent will improve by the same amount. Meta's [methodology](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology) describes 113 DeepSWE tasks across 91 repositories with `mini_swe_agent_v2`, and 108 OSWorld tasks with a shared 256K-token compaction window. The table also compares **xhigh** reasoning for 1.5 with **high** for 1.0; it is not a same-budget model-only ablation. Some other comparison rows combine third-party leaderboard values, Meta runs, and provider-reported scores. A useful reading is *promising reported performance*, not a universal ranking.

## A million-token claim meets a memory budget

Glimmer 1.5's [architecture](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) repeats three local-attention layers and one global layer, with a 2,048-token sliding window for local attention. Meta lists **1M+ context** and separate quantization-aware-trained INT4 and NVFP4 versions, with optional DFlash-2 speculative-decoding drafters. The [getting-started guide](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md) puts the recommended GGUF model at **17.4 GB**, plus **1.9 GB** for its drafter; full-precision BF16 weights are **59.6 GB**, plus **5.5 GB** for the drafter. Those are artifact sizes, not total memory needed while serving a long conversation.

Meta estimates about **22 GiB** for 4-bit weights plus a one-million-token KV cache, *before* another **2.5–3.5 GiB** of runtime and activation buffers. Its own [deployment chart](https://research.meta.ai/blog/muse-glimmer-1-5#optimized-for-local-deployment) says a 24-GiB GPU fits 512K context, or 1M with vision-encoder CPU offload. The [throughput chart on the same page](https://research.meta.ai/blog/muse-glimmer-1-5#optimized-for-local-deployment) measures batch-one inputs only up to **128K**; it is not a measured million-token speed curve. Model capacity, a particular export's ceiling, configured server limit, and usable speed are four different questions.

## Pick the checkpoint before you pick the machine

For `llama.cpp`, Meta recommends its GGUF release. Its NVFP4 checkpoint targets NVIDIA Blackwell; the packed INT4 safetensors are aimed at engine authors and are **not** a drop-in load for standard engines. The [guide](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md) links reference engine changes and warns that upstream native support is still landing, so its performance claims should not be read as a promise for an unmodified runtime.

Meta also released [muse-inference](https://github.com/meta-models/muse-inference), a local server with agent integrations. Its current README asks for Apple silicon on macOS 26.2 or newer, or a compatible Linux GPU setup; its default Apple/CUDA download is **text-only**, with an explicit variant needed for images. These are runtime details, not limitations of the model's stated input modalities. The [model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) cautions that multi-step agents still make mistakes and recommends human confirmation before irreversible actions.

If you want to try it, choose a supported format and a modest context limit first. Run a small, checkable coding task against another model in the **same** agent harness and reasoning budget, then measure completion, latency, memory, and tool-call errors. That test will tell you more about your machine and workflow than a one-million-token label or a single leaderboard row.

## Sources

- [Meta's Muse Glimmer 1.5 announcement, December 18, 2026](https://research.meta.ai/blog/muse-glimmer-1-5)
- [Official full-precision model card and benchmark table](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
- [Meta's evaluation methodology report](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology)
- [Official getting-started guide and checkpoint formats](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md)
- [muse-inference repository and current platform requirements](https://github.com/meta-models/muse-inference)
