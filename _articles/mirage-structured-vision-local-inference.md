---
layout: article
title: "Mirage Turns Images into Data, with a Privacy Catch"
short_title: "Mirage's Structured Vision and Privacy Boundary"
date: 2026-11-08
type: "Article Bite"
read_time: "4 min read"
source_name: "Cactus Compute"
source_url: "https://cactuscompute.com/blog/mirage"
source_published: 2026-11-06
last_reviewed: 2026-11-08
tags:
  - Computer Vision
  - Vision-Language Models
  - Local AI
summary: "Cactus Compute's compact Mirage model returns a reusable visual record, but the public browser demo attempts to transmit that record after local inference."
card_image: "/assets/images/articles/mirage-structured-vision-local-inference/local-vision-result-boundary.svg"
card_image_alt: "Original flow diagram: a photo is processed locally by Mirage into a structured record; an optional text model can answer questions from it, while Cactus's public browser sandbox separately attempts to transmit the full result JSON."
additional_sources:
  - name: "Structured perception experiment"
    url: "https://cactuscompute.com/blog/structured-perception"
  - name: "Mirage model repository"
    url: "https://huggingface.co/Cactus-Compute/mirage"
  - name: "Cactus runtime repository"
    url: "https://github.com/cactus-compute/cactus"
---

Point Mirage at a stop sign and it does more than say *stop sign*. In [Cactus Compute's November 6 release](https://cactuscompute.com/blog/mirage), the compact vision model returns a description, object boxes and masks, detected writing, and relationships that an app can inspect separately. The interesting part is the **record**: perceive an image once, then reuse its fields for an overlay, a bounded choice, or a question passed to another model. But the public browser demo has a privacy boundary that its “runs locally” label does not explain.

## One image, several kinds of evidence

Mirage's [released 2-bit example](https://cactuscompute.com/blog/mirage#what-comes-back) identifies a stop sign and its pole, places boxes around them, and draws masks. Asked separately to choose among *stop*, *yield* and *speed limit*, it assigns **78% to stop**. The same example exposes an OCR mistake: its rendering of the sign includes an incorrect accent in “ARRÉT.” A useful prediction is not a guarantee that every field is right.

The model has **51.3 million parameters**, with a **21.6 MB** quantized weights file; that file size does not include the engine or working memory. Its shared image encoder feeds detection and mask heads, a reader for cropped text regions, and a short decoder for the scene record. That division matters for developers: a box identifies *where* a finding came from, while an object ID lets a relation refer to the same finding. It is not merely a paragraph of image description. The [Python API](https://cactuscompute.com/blog/mirage#get-started) can request selected sections or fields, or constrain an `extract` call to choices supplied by the app. Cactus also publishes [model files](https://huggingface.co/Cactus-Compute/mirage) and [native, Python and WebAssembly runtime builds](https://huggingface.co/Cactus-Compute/cactus).

<figure class="article-figure">
  <div class="article-figure-scroll" tabindex="0" role="region" aria-label="Scrollable diagram of Mirage local inference, structured output, optional text model, and the browser sandbox's outbound result">
    <a href="{{ '/assets/images/articles/mirage-structured-vision-local-inference/local-vision-result-boundary.svg' | relative_url }}">
      <img src="{{ '/assets/images/articles/mirage-structured-vision-local-inference/local-vision-result-boundary.svg' | relative_url }}" width="960" height="650" loading="lazy" decoding="async" alt="Photo pixels enter a browser worker for local Mirage inference. The output is a structured record of scene, objects, text, masks and relations. That record may feed an optional text model; separately, the public sandbox code attempts to send the entire result JSON to a remote database after inference. The latter is not a requirement of native inference.">
    </a>
  </div>
  <figcaption>LiteBites synthesis of the <a href="https://cactuscompute.com/blog/mirage">model release</a> and the inspected <a href="https://cactuscompute.com/_next/static/chunks/6394-969322b3711b6d5b.js">public sandbox page code</a>. The outbound arrow means a code-level <em>attempt</em>, not verified delivery for any particular run; it does not describe offline/native installations. On narrow screens, swipe horizontally or <a href="{{ '/assets/images/articles/mirage-structured-vision-local-inference/local-vision-result-boundary.svg' | relative_url }}">open full resolution ↗</a>.</figcaption>
</figure>

## When a text model reads the record

Cactus's [linked experiment](https://cactuscompute.com/blog/structured-perception#read-the-mistakes-as-well-as-the-score) fed Mirage's observations to an unchanged Qwen3-0.6B, which never saw the photo. For “What drink is shown?”, Mirage named a wine bottle and glasses; Qwen answered **wine** and received full credit on that question. The observation also invented or misread other details, including garbled label text. In another photo, Mirage omitted a skateboard and Qwen answered **car** from the misleading record. The second model cannot recover visual evidence the first one failed to record.

On **256 VQAv2 questions from 128 images**, the authors' recorded VQA-consensus scores were **31.25/100** with Mirage's record and full trace, **33.09** without the trace, and **22.23** with another image's record. The trace did not show a reliable benefit. This is an exploratory *two-model interface* result, not Mirage-only accuracy or a comparison against a full vision-language model. Cactus released the [protocol, recorded answers and runnable code](https://cactuscompute.com/experiments/mirage-qwen/README.md); those records can be checked, but we have not rerun image inference. The reported Galaxy S26 latency and broad OCR or segmentation quality likewise need independent, task-specific tests.

## Local computation is not a privacy policy

In the [inspected browser worker](https://cactuscompute.com/cactus/mirage.worker.js), image RGB goes into a locally loaded WebAssembly model. We found no raw-photo upload in that first-party inference path. **After a successful run, however, [the sandbox page code](https://cactuscompute.com/_next/static/chunks/6394-969322b3711b6d5b.js) attempts to insert the entire result JSON into a remote database**, along with run metadata and a session ID. Recognized writing or descriptions can therefore leave the browser even when the original pixels do not. This is evidence of an attempted send in code, not confirmation that any particular request was received; the page also loads analytics.

For a non-sensitive photo, try the [sandbox](https://cactuscompute.com/blog/mirage#sandbox) and inspect both correct and incorrect fields. For private images, use the [native offline deployment path](https://cactuscompute.com/blog/needle-python-docs#offline-devices) instead of assuming the demo is results-private; the Python wrapper's separate [usage telemetry](https://github.com/cactus-compute/cactus/blob/main/cactus/_telemetry.py) can be disabled with `CACTUS_TELEMETRY=0`. Before building a camera overlay, label reader or visual Q&A tool around Mirage, test the exact task's missed objects, OCR errors and output limits against checked examples. Compact, reusable perception is the proposition—not a promise that every record is complete.

## Sources

- [Cactus Compute — Mirage release, November 6, 2026](https://cactuscompute.com/blog/mirage)
- [Cactus Compute — structured perception, examples and VQA experiment](https://cactuscompute.com/blog/structured-perception)
- [Mirage + Qwen experiment archive and protocol](https://cactuscompute.com/experiments/mirage-qwen/README.md)
- [Released Mirage model files](https://huggingface.co/Cactus-Compute/mirage)
- [Cactus runtime builds](https://huggingface.co/Cactus-Compute/cactus)
- [Browser inference worker](https://cactuscompute.com/cactus/mirage.worker.js)
- [Public sandbox page code containing the result insert](https://cactuscompute.com/_next/static/chunks/6394-969322b3711b6d5b.js)
- [Python API and offline deployment](https://cactuscompute.com/blog/needle-python-docs)
- [Python wrapper telemetry implementation](https://github.com/cactus-compute/cactus/blob/main/cactus/_telemetry.py)
