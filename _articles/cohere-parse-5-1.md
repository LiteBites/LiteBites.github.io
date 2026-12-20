---
layout: article
title: "Cohere Parse 5.1 Is Faster, More Multilingual—and Still Expects Page Images"
short_title: "Cohere Parse 5.1"
date: 2026-12-20
type: "Article Bite"
read_time: "3 min read"
source_name: "Cohere"
source_url: "https://cohere.com/blog/parse-5-1"
source_published: 2026-12-16
last_reviewed: 2026-12-20
tags:
  - Document Parsing
  - Optical Character Recognition
  - Vision-Language Models
  - Efficient Inference
summary: "Cohere's Parse 5.1 widens language support and raises reported page throughput, but its API still needs image inputs and its benchmark gains are vendor-measured."
additional_sources:
  - name: "Parse 5.1 release notes"
    url: "https://docs.cohere.com/changelog/parse-v5-1"
  - name: "Parse API reference"
    url: "https://docs.cohere.com/reference/parse"
  - name: "Parse model documentation"
    url: "https://docs.cohere.com/docs/parse"
  - name: "Parse deprecations"
    url: "https://docs.cohere.com/docs/deprecations"
---

## The page-image upgrade

A PDF is not something you can hand directly to Cohere's Parse API. It wants an **image of a page**. That detail is easy to miss beneath the bigger numbers in [Cohere's Parse 5.1 launch](https://cohere.com/blog/parse-5-1): support for **80 languages** rather than nine, and **8.7 pages per second** rather than 2.3 for Parse 5.0 in Cohere's single-H100 test. The [release note](https://docs.cohere.com/changelog/parse-v5-1) and launch post carry a December 16, 2026 publication date (UTC).

Parse 5.1 (`parse-v5.1`) is a **2.3-billion-parameter** vision-language document parser with an 8,192-token context, according to the release note. It turns page images into Markdown for search and retrieval-augmented generation (RAG). Its language expansion includes Chinese, Hindi, Russian, Thai, Hebrew and Persian. Cohere also reports better handling of tables, scans and photographed documents. These are claims about the new parser and Cohere's evaluations, not a guarantee for every input language or capture condition.

## What an integration actually sends back

The [Parse endpoint](https://docs.cohere.com/reference/parse) accepts a remote image URL or a base64-encoded image data URI; it does **not** accept a raw PDF or PDF URL. To ingest a PDF, render its pages as images first and send those images to Parse. The default response is Markdown, with tables embedded as HTML and image references paired with descriptions. Setting `output_format` to `blocks` instead returns ordered text, image and table regions, with bounding boxes where available. That is useful for layout-aware downstream work, but it is **not** schema-directed extraction into a custom JSON record.

The API has image-size limits, and `MAX_TOKENS` in a response means the output was truncated. A real ingestion pipeline still needs page rendering, ordering, retries and checks for incomplete results. Cohere says existing Parse 5.0 API inputs and outputs remain compatible: change the model name to `parse-v5.1`. Its [deprecation notice](https://docs.cohere.com/docs/deprecations) lists February 15, 2027 for Parse 5.0 on the API and Microsoft Foundry, while older private containers no longer receive updates.

## Read the scores as a vendor evaluation

Cohere reports **78.5/100**, the mean of headline scores across 12 document-parsing benchmarks, more than nine points above Parse 5.0. Nine benchmarks are public; **three evaluation sets are Cohere's internal data**. The public benchmarks use samples of about 400 pages each rather than every available page. On ParseBench 2, Cohere reports **88.1** for 5.1 versus **80.9** for 5.0, averaging text, formatting, tables and forms; **layout and charts are not scored** in that table. It also reports **89.6 versus 71.0** on multilingual MDPBench. These numbers are useful signals, but they are not independent reproduction or an accuracy percentage over a pooled set of all pages.

The throughput result is similarly specific: roughly 6,900 benchmark pages, one NVIDIA H100, and **up to 256 pages in flight**. It measures a heavily concurrent serving setup, not how long a lone page takes. Cohere prices its API at **$1 per 1,000 pages**, down from $1.50, but its cross-provider cost comparisons use selected service tiers and estimated token charges for frontier models. Neither the price chart nor a throughput figure replaces a workload-specific cost test.

## Before switching a document pipeline

Try Parse 5.1 and your current parser on the same representative page images: clean PDFs rendered to pages, small table text, phone photos, and the languages your users actually send. Compare text and table fidelity, page-rendering overhead, truncated outputs, end-to-end latency and per-page cost under your own concurrency. For teams moving from 5.0, the model-name swap may be small; proving that the *whole pipeline* improved takes more than a leaderboard row. Cohere's release materials do not link a Parse 5.1 research paper, so this is a release analysis rather than a Paper Bite.

## Sources

- [Cohere's Parse 5.1 launch post, December 16, 2026 (UTC)](https://cohere.com/blog/parse-5-1)
- [Parse 5.1 release notes, December 16, 2026](https://docs.cohere.com/changelog/parse-v5-1)
- [Parse API reference: accepted inputs, outputs and limits](https://docs.cohere.com/reference/parse)
- [Parse model documentation](https://docs.cohere.com/docs/parse)
- [Parse 5.0 deprecations](https://docs.cohere.com/docs/deprecations)
