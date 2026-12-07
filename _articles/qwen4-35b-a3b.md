---
layout: article
title: "Qwen4-35B-A3B Opens a Smaller Door into the Qwen4 Family"
short_title: "Qwen4-35B-A3B and the Qwen4 Family"
date: 2026-12-07
type: "Article Bite"
read_time: "4 min read"
source_name: "Hugging Face and the Qwen Team"
source_url: "https://huggingface.co/blog/qwen4"
source_published: 2026-12-04
last_reviewed: 2026-12-07
tags:
  - AI Models
  - Mixture of Experts
  - Multimodal AI
  - Efficient Inference
  - Open Models
summary: "Qwen4-35B-A3B brings the Qwen4 hybrid architecture to downloadable weights, but its active-parameter name hides a much larger checkpoint, and its family mixes hosted and open releases."
card_image: "/assets/images/articles/qwen4-35b-a3b/family-map.svg"
card_image_alt: "Three-stage family map: Qwen3.8-Flash-Next previewed the architecture with open weights, Qwen4-Max launched as a hosted flagship, and Qwen4-35B-A3B brought downloadable Qwen4 weights under Apache 2.0."
additional_sources:
  - name: "Qwen4-35B-A3B model card and files"
    url: "https://huggingface.co/Qwen/Qwen4-35B-A3B"
  - name: "Qwen4-35B-A3B FP8 model card"
    url: "https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8"
  - name: "Qwen4-Max announcement"
    url: "https://qwen.ai/blog?id=qwen4-max"
  - name: "Qwen3.8-Flash-Next announcement"
    url: "https://qwen.ai/blog?id=qwen3.8-flash-next"
  - name: "Artificial Analysis Qwen4-35B-A3B results"
    url: "https://artificialanalysis.ai/models/qwen4-35b-a3b"
---

A model named **Qwen4-35B-A3B** sounds small enough to mistake for a three-billion-parameter download. It is neither that small nor just a scaled-down version of the hosted flagship. Qwen [published its open-weight checkpoint](https://huggingface.co/Qwen/Qwen4-35B-A3B) on December 3, 2026; a [Hugging Face and Qwen walkthrough](https://huggingface.co/blog/qwen4) followed on December 4. The release makes Qwen4's hybrid attention design inspectable and deployable outside Qwen's cloud, with both standard and [FP8 weights](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) under Apache 2.0.

## Three releases, different jobs

The family did not begin with this download. [Qwen3.8-Flash-Next](https://qwen.ai/blog?id=qwen3.8-flash-next), announced August 26, was an open-weight **architectural preview**: it combined Gated DeltaNet, Qwen Sparse Attention, gated residual streams and n-gram embeddings before Qwen4 had a downloadable name. It is a Qwen3.8 checkpoint, not a Qwen4-35B variant. Its weights use a different, Qwen Community license.

[Qwen4-Max](https://qwen.ai/blog?id=qwen4-max) arrived November 16 as the **hosted flagship**. Qwen describes a 2.4-trillion-parameter backbone, 71 billion active per token, plus 328 billion n-gram embedding parameters. Its announcement documents QwenCloud and product access, but does not release Max weights. The December **Qwen4-35B-A3B** is the downloadable, much smaller member of the same architectural line—not a local copy of Max. Its separately hosted QwenCloud version also offers built-in tools that should not be assumed to ship inside the weights.

<figure class="article-figure">
  <div class="article-figure-scroll" tabindex="0" role="region" aria-label="Scrollable timeline of Qwen architecture preview, hosted flagship, and open-weight release">
    <a href="{{ '/assets/images/articles/qwen4-35b-a3b/family-map.svg' | relative_url }}"><img src="{{ '/assets/images/articles/qwen4-35b-a3b/family-map.svg' | relative_url }}" width="1080" height="460" loading="lazy" decoding="async" alt="Family sequence: August 26 Qwen3.8-Flash-Next was an open-weight architecture preview under the Qwen Community license; November 16 Qwen4-Max was a hosted flagship without released weights; December 3 Qwen4-35B-A3B was an open-weight Apache-2.0 model with an FP8 variant. The three are distinct models, not interchangeable checkpoints."></a>
  </div>
  <figcaption>LiteBites synthesis of the <a href="https://qwen.ai/blog?id=qwen3.8-flash-next">architecture preview</a>, <a href="https://qwen.ai/blog?id=qwen4-max">Max launch</a> and <a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">35B release</a>. Access and licenses differ; the cards are not a size-for-size benchmark. On narrow screens, swipe horizontally or <a href="{{ '/assets/images/articles/qwen4-35b-a3b/family-map.svg' | relative_url }}">open full resolution ↗</a>.</figcaption>
</figure>

## What the 35B name leaves out

In the [model card](https://huggingface.co/Qwen/Qwen4-35B-A3B), **35B** describes the main language model and **A3B** its roughly three billion active parameters per token. The released model also has about **20B n-gram embedding parameters** and a **2B multi-token-prediction module**. [Hugging Face's walkthrough](https://huggingface.co/blog/qwen4) puts activation nearer **3.8B** and describes roughly **56B** parameters for the main model and n-gram embeddings. The model card separately lists a roughly **2B** MTP module, while the [Hub listing](https://huggingface.co/Qwen/Qwen4-35B-A3B) reports **57B** parameters for the released checkpoint; these are approximate, differently scoped descriptions, not exact addends or competing exact totals. Sparse activation saves computation; it does not make the rest of the checkpoint disappear.

The 40-layer decoder repeats **three Gated DeltaNet layers and one Qwen Sparse Attention layer**, each paired with mixture-of-experts routing. DeltaNet carries history through a compact state; sparse attention selects relevant earlier tokens rather than attending to the entire sequence densely. N-gram embeddings add local token-pattern capacity, while a vision encoder handles image and video inputs. The checkpoint outputs text, and its configured native context is **1,048,576 tokens**. That limit describes model support, not the cost or reliability of serving a million-token request on a given machine. [Hugging Face's serving walkthrough](https://huggingface.co/blog/qwen4) uses a single H200 for its BF16 recipe; its reported 22% MTP speed gain is specifically on an Apple M5 with a Q4 quantization and three draft tokens, not a general speed guarantee.

## The chart is not one independent test

Qwen's [model-card chart](https://huggingface.co/Qwen/Qwen4-35B-A3B) puts the 35B model ahead of Qwen3.8-Flash-Next on DeepSWE v1.1 (**61.8 vs 58.7**) but behind it on Terminal Bench 4.1 (**21.2 vs 24.2**). The chart credits some rows to Artificial Analysis and Mercor, while **Work360 is Qwen's own benchmark**. [Artificial Analysis's model page](https://artificialanalysis.ai/models/qwen4-35b-a3b) provides separately inspectable results for some tasks; neither a reused leaderboard score nor a Hugging Face reproduction of the chart makes the entire comparison independent. Different harnesses, access paths and task types matter more than a single combined ranking.

For a practical trial, compare the open BF16 or FP8 checkpoint with the **hosted 35B API** as distinct deployments. Budget for the full weights and long-context memory, pin and review the repository code if using the reference tokenizer's `trust_remote_code=True`, and measure your own image, video and tool-use workload. The family map helps choose *which* Qwen4 to test; it cannot substitute for testing that model under the settings you will actually use.

## Sources

- [Hugging Face and Qwen — Welcome Qwen 4: Cutting-edge intelligence on-device](https://huggingface.co/blog/qwen4)
- [Qwen — Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Qwen — Qwen4-35B-A3B-FP8 model card](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)
- [Qwen — Qwen4-Max announcement](https://qwen.ai/blog?id=qwen4-max)
- [Qwen — Qwen3.8-Flash-Next announcement](https://qwen.ai/blog?id=qwen3.8-flash-next)
- [Artificial Analysis — Qwen4-35B-A3B model results](https://artificialanalysis.ai/models/qwen4-35b-a3b)
