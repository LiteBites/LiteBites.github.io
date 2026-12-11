---
layout: post
title: "Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge"
short_title: "Schema-Mem"
date: 2026-12-11
type: "Paper brief"
read_time: "6 min read"
venue: "arXiv preprint, v1"
tags:
  - Memory Management
  - Information Retrieval
  - Open-Domain Question Answering
summary: "Schema-Mem turns conversation turns into linked, revisable fact units and retrieves them alongside the original dialogue; its reported answer gains come with costlier memory construction and imperfect extraction."
card_image: "/assets/images/papers/schema-mem/two-memory-stores.svg"
card_image_alt: "LiteBites diagram showing separate original-utterance and fact-unit stores, with extracted facts linked and updated before both stores supply an answer."
paper_url: "https://arxiv.org/abs/2612.03541v1"
code_url: "https://github.com/JiajunZhu530/Schema-Mem/tree/2e2b33b394c4"
---

A user says they went hiking after a long break. The relevant clue may be buried in a message about several other events, while a second clue sits many conversations earlier. A memory that stores only whole messages must find and combine both. **Schema-Mem** instead extracts small factual units, links related ones, and revises them as the conversation develops. It also keeps the original utterances: a compact fact is a retrieval aid, not a substitute for its source. This reading follows the [December 2, 2026 arXiv v1 preprint](https://arxiv.org/abs/2612.03541v1), not later revisions or an independently reproduced system.

## When a conversation is too coarse a unit

The authors identify two problems with utterance-level memory. A single message can **entangle** an important fact with unrelated details; related facts in separate turns can remain **fragmented**. Search may return the wrong message or miss the relationship needed to answer a question. Their [Figure 1](https://arxiv.org/html/2612.03541v1#S1.F1) illustrates the distinction. This is the paper's motivating diagnosis, not proof that every existing conversational memory fails in the same way.

The central bet is to make **a fact, not a turn**, the unit that gets connected and updated. The system is an external memory workflow around a language model; it does not train new model weights each time a user speaks. This matters for an assistant that must remember changing preferences, dates, and relationships without putting an entire chat history into every answer.

## Two stores, one answer

On each turn, Schema-Mem records the utterance, timestamp, summary, keywords, and topic tags in an **utterance repository**. Separately, a model extracts propositions from the new turn, using the **three preceding turns** as context. Each **schema unit** holds a proposition's text, predicate-and-argument keywords, timestamp, and associated tags. These units enter a second, structured memory repository. The two stores serve different purposes: one retains source dialogue, the other makes individual claims easier to search and connect. [Paper §3.1](https://arxiv.org/html/2612.03541v1#S3.SS1).

For every new unit, the system proposes historical neighbors using a weighted combination of **BM25 lexical matching and embedding similarity**. A batched LLM check decides which candidate links are relevant. Another batched step refines the new unit **and selected historical units** to add detail or handle conflicts. The authors describe this as evolving memory, but the step still depends on the model's extraction and judgment; a link or update is not inherently verified truth. In the evaluated setup, the candidate count for linking and updating is five, and the lexical–semantic weight favors the semantic side (α = 0.7). [Paper §§3.2–3.3 and §4.1](https://arxiv.org/html/2612.03541v1#S3.SS2).

<figure class="article-figure">
  <div class="article-figure-scroll" tabindex="0" role="region" aria-label="Scrollable diagram of Schema-Mem's two memory stores and answer path">
    <a href="{{ '/assets/images/papers/schema-mem/two-memory-stores.svg' | relative_url }}"><img src="{{ '/assets/images/papers/schema-mem/two-memory-stores.svg' | relative_url }}" width="1200" height="700" loading="lazy" decoding="async" alt="A conversation turn feeds two retained stores: original utterances and extracted fact units. New fact units are linked to, and may revise, earlier units. A query retrieves relevant facts, linked neighbors, and original utterances for the answering model." /></a>
  </div>
  <figcaption>Original LiteBites synthesis of the <a href="https://arxiv.org/html/2612.03541v1#S3">v1 method, §3</a>. The lanes are different memory representations, not separate agents or a measured execution trace. On narrow screens, swipe horizontally or <a href="{{ '/assets/images/papers/schema-mem/two-memory-stores.svg' | relative_url }}">open the full-resolution diagram ↗</a>.</figcaption>
</figure>

At answer time, the system extracts query keywords, retrieves matching schema units and their linked neighbors, and also retrieves semantically relevant original utterances. All three sources go to the answering model. The original dialogue can provide context lost when a sentence was compressed into a proposition. This is a **retrieval-plus-generation** design, not a guarantee that the retrieved text actually supports every generated answer. [Paper §3.4](https://arxiv.org/html/2612.03541v1#S3.SS4).

## Where the reported gains hold—and where they do not

The authors test on **LoCoMo** and **LongMemEval**, using either GPT-4o-mini or Qwen2.5-3B as the answering backbone. LoCoMo reports answer F1 and BLEU-1 across four question types; lower average rank across types is better. LongMemEval also uses **GPT-4o to judge answer accuracy**, which is distinct from the GPT-4o-mini backbone. Its v1 evaluation samples **100 five-session episodes**, not the entire benchmark. These are author-run comparisons, not an independent replication. [Paper §4.1, Tables 1–2, Appendix A](https://arxiv.org/html/2612.03541v1#S4.SS1).

With GPT-4o-mini on LoCoMo, Schema-Mem has higher category F1 than A-Mem on multi-hop (**30.78 vs 27.02**), temporal (**51.04 vs 45.85**), open-domain (**15.09 vs 12.14**), and single-hop questions (**49.49 vs 44.65**). The smaller backbone breaks any universal-win story: with **Qwen2.5-3B**, Schema-Mem's **23.76** temporal F1 trails A-Mem's **27.59**, even though Schema-Mem's average F1 rank across the four categories is better. Read these as answers scored under the paper's benchmark protocol, not evidence of better memory for every user or query. [Table 1](https://arxiv.org/html/2612.03541v1#S4.T1).

On the sampled LongMemEval episodes with GPT-4o-mini, Schema-Mem reports **0.66 GPT-4o-judged accuracy** against **0.60 for Zep** and **0.58 for A-Mem**. With Qwen2.5-3B, the corresponding Schema-Mem result is **0.16**, against **0.14 for A-Mem**. The latter gap is small, and Table 2 supplies no uncertainty interval for that row; Appendix E provides a separate three-seed comparison for the GPT-4o-mini setting. Do not turn this into a claim of robust improvement across all random samples. [Table 2 and Appendix E](https://arxiv.org/html/2612.03541v1#S4.T2).

Ablations make the design more interpretable. Under the GPT-4o-mini setup, the full system scores **44.24 aggregate LoCoMo F1** and **0.66 LongMemEval accuracy**. Removing all schema machinery gives **40.91** and **0.40**; retaining the pipeline but removing LLM link verification gives **42.73** and **0.60**. These aggregate changes support the combined design under this protocol, not a claim that each component helps every category: removing linking slightly raises LoCoMo *single-hop* F1. [Table 3](https://arxiv.org/html/2612.03541v1#S4.T3).

## What the memory pays for

The cost shifts between phases. In the authors' LoCoMo/GPT-4o-mini comparison with A-Mem, processing an utterance takes **22.48 vs 11.25 seconds** and **3,061.30 vs 1,953.99 tokens**. Answering a query takes **2.75 vs 3.18 seconds** and **4,584.85 vs 10,341.29 tokens**. The method makes memory construction roughly twice as slow in that test while reducing answer-time context. Moving construction off the user-facing path is a plausible deployment choice, not something the benchmark demonstrates as an end-to-end speedup. [Table 4](https://arxiv.org/html/2612.03541v1#S4.T4).

Extraction is a second cost: **86.4% of 1,000 sampled propositions** were judged supported by their source conversations. The rest included mild over-generalizations or unsupported details (**9.1%**), speaker/context mixing (**1.9%**), and clearly unsupported facts (**2.6%**). Of the **136 unsupported units** traced in the paper, one had an identified harmful retrieval-to-answer chain. That audit describes observed propagation in this sample; it is not a reliability guarantee for another collection. [§4.5 and Figure 4](https://arxiv.org/html/2612.03541v1#S4.SS5).

## Before adopting the pattern

- **Keep provenance beside extracted facts.** A proposition may be easier to retrieve than a turn, but retain timestamps and original dialogue so an answer can be checked against its source.
- **Evaluate changing facts, not only static recall.** Ask whether an update revises the right historical unit and whether both old and new statements remain interpretable.
- **Separate write cost from read cost.** Budget extraction, linking, and updates per utterance; then measure answer latency and retrieved context per query on your own history.
- **Audit the exceptions.** The Qwen temporal result, sampled LongMemEval episodes, and unsupported propositions matter more for deployment judgment than a headline rank alone.
- **Pin artifacts carefully.** The [author's repository](https://github.com/JiajunZhu530/Schema-Mem/tree/2e2b33b394c4) appeared after v1 submission; it is not established as the exact evaluated v1 revision, and the repository does not currently provide a license file. Check code and permission terms separately before reusing it.

## Links

- [Schema-Mem paper, arXiv v1](https://arxiv.org/abs/2612.03541v1)
- [Versioned full text, method figures, and result tables](https://arxiv.org/html/2612.03541v1)
- [Versioned PDF](https://arxiv.org/pdf/2612.03541v1)
- [Subsequently released author repository (not a verified v1 evaluation commit)](https://github.com/JiajunZhu530/Schema-Mem/tree/2e2b33b394c4)
- [arXiv figure-reuse guidance for this paper's nonexclusive distribution license](https://info.arxiv.org/help/license/reuse.html)
