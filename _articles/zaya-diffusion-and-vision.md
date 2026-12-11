---
layout: article
title: "Two ZAYA Paths: Diffusion for Faster Text, Vision for Understanding Images"
short_title: "ZAYA: Diffusion and Vision"
date: 2026-12-11
type: "Article Bite"
read_time: "3 min read"
source_name: "Zyphra"
source_url: "https://www.zyphra.com/our-work/zaya1.5-8b-diffusion"
source_published: 2026-12-10
last_reviewed: 2026-12-11
tags:
  - AI Models
  - Efficient Inference
  - Multimodal AI
summary: "Zyphra's new ZAYA1.5-8B-Diffusion accelerates text decoding, while the earlier ZAYA1-VL-8B adds image understanding; their similar names conceal different jobs and evidence."
card_image: "/assets/images/articles/zaya-diffusion-and-vision/two-paths.svg"
card_image_alt: "LiteBites diagram contrasting the vision model's image-token processing with the diffusion model's draft-and-verify text decoding"
additional_sources:
  - name: "ZAYA1.5-8B-Diffusion model card"
    url: "https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion"
  - name: "ZAYA1-VL-8B announcement"
    url: "https://www.zyphra.com/our-work/zaya1-vl-8b"
  - name: "ZAYA1-VL-8B model card"
    url: "https://huggingface.co/Zyphra/ZAYA1-VL-8B"
  - name: "ZAYA1-VL technical report"
    url: "https://arxiv.org/abs/2605.08560v1"
  - name: "ZAYA1-VL technical report HTML and Figure 7"
    url: "https://arxiv.org/html/2605.08560v1"
---

“Diffusion” and “vision” sound like two ways to generate pictures. In Zyphra's ZAYA family, neither label means that. The [new ZAYA1.5-8B-Diffusion](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion), announced December 10, is a **text model** that drafts tokens in parallel to speed its own decoding. [ZAYA1-VL-8B](https://www.zyphra.com/our-work/zaya1-vl-8b), released in May, **reads images and produces text**. The interesting connection is how each uses noncausal attention at a different point in the workflow.

## Two branches, not a head-to-head race

The May vision-language model builds on ZAYA1's language backbone. It adds a vision encoder and pathways specific to image tokens for tasks such as document understanding, OCR, and visual grounding. The December model instead continues the ZAYA1 pretrained base with training for agent sessions and a masked-token drafting objective. Zyphra had shown an earlier [ZAYA1 diffusion preview](https://www.zyphra.com/our-work/zaya1-8b-diffusion-preview) in May, but its speed claims are **not** the new release's measurements.

The names also obscure parameter accounting. Zyphra describes the new model as an **8.8-billion-parameter backbone**, with **1.3 billion active** per token; its [model card](https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion) lists another **0.67 billion** draft-head parameters, for about **9.5 billion** checkpoint parameters. The VL announcement describes the model as **“8B” with 700 million active parameters**, while its [technical report](https://arxiv.org/abs/2605.08560v1) counts **9.2 billion total and 1.4 billion active including the vision encoder**. The two sources use different accounting scopes; neither figure should be treated as a checkpoint download size.

<figure class="article-figure">
  <div class="article-figure-scroll" tabindex="0" role="region" aria-label="Scrollable comparison of the ZAYA vision and diffusion decoding paths">
    <a href="{{ '/assets/images/articles/zaya-diffusion-and-vision/two-paths.svg' | relative_url }}"><img src="{{ '/assets/images/articles/zaya-diffusion-and-vision/two-paths.svg' | relative_url }}" width="1600" height="850" loading="lazy" decoding="async" alt="Two separate paths: May's vision model encodes images with bidirectional image-token attention and generates text causally; December's text model drafts masked tokens and verifies them with the same weights before committing text."></a>
  </div>
  <figcaption>LiteBites synthesis from Zyphra's <a href="https://www.zyphra.com/our-work/zaya1-vl-8b">vision-model announcement</a> and <a href="https://www.zyphra.com/our-work/zaya1.5-8b-diffusion">diffusion-model announcement</a>. The lanes describe different mechanisms, not comparable performance or a direct conversion between checkpoints. On narrow screens, swipe horizontally or <a href="{{ '/assets/images/articles/zaya-diffusion-and-vision/two-paths.svg' | relative_url }}">open full resolution ↗</a>.</figcaption>
</figure>

## What “diffusion” actually speeds up

ZAYA1.5 prepares a block of token candidates using one masked-block diffusion step. The **same model weights** then check the current draft against their ordinary next-token probabilities, accept a valid prefix, and prepare the next draft in the same forward pass. A small Markov head helps the drafted tokens account for their neighbors. Verification is the crucial brake: Zyphra says the committed output retains the autoregressive sampling distribution rather than blindly trusting a parallel draft.

Zyphra [reports](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion) a **2.1×** decode speedup for one request and **1.4×** at 128 concurrent requests versus **the same weights** decoded one token at a time. This is on one B200 with FP8, measuring *decode time only*, not complete agent-task latency. Its **61.1% SWE-bench Verified** result is a company-run harness result, not an independent reproduction. The [model card](https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion) says the fast mode needs Zyphra-enabled vLLM; a standard Transformers run decodes autoregressively without the draft-head speedup.

## Vision's noncausal step happens earlier

The [VL model](https://huggingface.co/Zyphra/ZAYA1-VL-8B) feeds images through a Qwen2.5-VL vision encoder and a projector into the language model. Its image tokens can attend to one another in both directions, and vision-specific LoRA weights add capacity along that input path. **Generated answer text still follows an autoregressive order.** Its [report](https://arxiv.org/abs/2605.08560v1) evaluates visual question answering, documents, and grounding; those scores cannot be placed beside ZAYA1.5's text-agent benchmarks as a shared leaderboard.

The paper's shortened [ablation experiments](https://arxiv.org/html/2605.08560v1) start from an aligned checkpoint and run pretraining on **3 million examples (about 6 billion total tokens)**, unless otherwise stated. In its image-attention comparison, bidirectional masking raises the document-and-image understanding average from **69.75 to 71.10**, while the perception-and-reasoning average slips from **54.80 to 54.62**. These are reported aggregate scores for that test, not a full-model-versus-ZAYA1.5 comparison.

<figure class="remote-publisher-image" data-source-url="https://arxiv.org/html/2605.08560v1">
  <a href="https://arxiv.org/html/2605.08560v1/ablations_bar_plot.png">
    <img src="https://arxiv.org/html/2605.08560v1/ablations_bar_plot.png" width="380" height="507" style="width:100%; max-width:380px; height:auto" loading="lazy" decoding="async" referrerpolicy="no-referrer" alt="Paper Figure 7: ablation bars for six ZAYA1-VL design choices. Image attention masking raises the understanding average from 69.75 to 71.10 with bidirectional attention while the perception and reasoning average changes from 54.80 to 54.62.">
  </a>
  <figcaption>Original, unmodified Figure 7 from the <a href="https://arxiv.org/html/2605.08560v1">ZAYA1-VL-8B Technical Report</a> by Hassan Shapourian, Kasra Hejazi, Olabode M. Sule, and Beren Millidge. The highlighted comparison is panel (b), not a ZAYA1.5 result. Article licensed <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; no author endorsement implied. The source chart has small labels; open the <a href="https://arxiv.org/html/2605.08560v1/ablations_bar_plot.png">original full-resolution image ↗</a> to zoom.
  </figcaption>
</figure>

If your workload is text-heavy agent execution, test ZAYA1.5 with the documented vLLM path and measure end-to-end completion, not just tokens per second. If you need to read a chart, document, or screen, evaluate ZAYA1-VL on your own images instead. Both checkpoints are Apache-2.0 releases, but the December model's full technical report was still forthcoming at review time. Similar model names are not a substitute for checking inputs, outputs, runtime, and evidence.

## Sources

- [ZAYA1.5-8B-Diffusion announcement — Zyphra](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion)
- [ZAYA1.5-8B-Diffusion model card — Zyphra](https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion)
- [ZAYA1-VL-8B announcement — Zyphra](https://www.zyphra.com/our-work/zaya1-vl-8b)
- [ZAYA1-VL-8B model card — Zyphra](https://huggingface.co/Zyphra/ZAYA1-VL-8B)
- [ZAYA1-VL-8B technical report, arXiv:2605.08560v1](https://arxiv.org/abs/2605.08560v1)
- [Original Figure 7 and its caption in the paper's HTML version](https://arxiv.org/html/2605.08560v1)
- [CC BY 4.0 license for the author-submitted paper](https://creativecommons.org/licenses/by/4.0/)
- [Earlier ZAYA1 diffusion preview — Zyphra](https://www.zyphra.com/our-work/zaya1-8b-diffusion-preview)
