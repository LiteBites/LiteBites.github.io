---
layout: article
title: "Qwen Code 1.0 Preview Is an Agent, Not a New Model"
short_title: "Qwen Code 1.0 Preview"
date: 2026-11-15
type: "Article Bite"
read_time: "3 min read"
source_name: "Qwen Team"
source_url: "https://github.com/QwenLM/qwen-code/releases/tag/v1.0.0-preview"
source_published: 2026-11-11
last_reviewed: 2026-11-15
tags:
  - AI Coding Agents
  - Developer Tools
  - Agent Safety
summary: "Qwen Code 1.0 Preview combines Qoder and Qwen Code agent capabilities in a standalone CLI, with provider choice and permission boundaries that deserve scrutiny."
card_image: "/assets/images/articles/qwen-code-1-preview/agent-provider-permission-boundaries.svg"
card_image_alt: "Original diagram of Qwen Code 1.0 Preview: a local coding-agent session connects to a chosen model provider, while file and shell actions pass through configurable permission checks; usage statistics form a separate opt-out path."
additional_sources:
  - name: "Qwen Code 1.0 Preview source"
    url: "https://github.com/QwenLM/qwen-code/tree/v1.0.0-preview"
  - name: "Separate Qwen Code v0.27.4 release"
    url: "https://github.com/QwenLM/qwen-code/releases/tag/v0.27.4"
---

The name sounds like a model launch, but [Qwen Code 1.0 Preview](https://github.com/QwenLM/qwen-code/releases/tag/v1.0.0-preview), released November 11, is a **coding agent**. It is software that reads a project, asks a chosen model what to do, and can use tools to make changes. The Qwen Team says this preview brings together *agent-harness capabilities* from Qoder and Qwen Code. It does not announce a newly trained coding model, nor does it establish that the combined agent outperforms another one.

## A preview beside the existing release track

The [preview release](https://github.com/QwenLM/qwen-code/releases/tag/v1.0.0-preview) offers standalone archives for macOS, Linux and Windows across supported architectures. The team says they run without a separate Node.js installation; that is distinct from requirements for building the tagged source. Users can sign in with a Qwen or Qoder account, or select QwenCloud, Alibaba Cloud Model Studio, or another compatible provider. **Available models and charges depend on the account and provider**, not on the CLI's version number. The release explicitly warns that interfaces, settings and behavior may change before 1.0 stabilizes.

There is a version trap here. Qwen Code also published a [separate v0.27.4 release](https://github.com/QwenLM/qwen-code/releases/tag/v0.27.4) on November 15, with managed-session, web-terminal and permission changes. That is not a changelog for the November 11 preview. Reading features from one track into the other would produce a more capable product on paper than the pinned preview actually establishes.

## What a developer can try

The [tagged README](https://github.com/QwenLM/qwen-code/blob/v1.0.0-preview/README.md) gives a small, testable workflow: start `qwen` inside a project, choose an account or provider with `/auth`, choose an available model with `/model`, and ask where the project's tests live. Then request a narrow edit, **review tool-permission prompts**, inspect `/diff`, and check the reported test results yourself. `qwen --continue` resumes the latest session in the same project context; `--resume` selects an earlier one. `qwen -p` runs a non-interactive request, but the README cautions users to configure authentication and permissions before unattended runs.

The code is [Apache-2.0](https://github.com/QwenLM/qwen-code/blob/v1.0.0-preview/LICENSE), while its [NOTICE](https://github.com/QwenLM/qwen-code/blob/v1.0.0-preview/NOTICE) identifies separately licensed components. That code license does not grant a license to every model or hosted service offered through a provider. The README also says community pull requests are temporarily paused, with reopening expected *after December 2026*; issues and suggestions remain welcome. An expectation is not a guaranteed reopening date.

<figure class="article-figure">
  <div class="article-figure-scroll" tabindex="0" role="region" aria-label="Scrollable diagram of Qwen Code's local agent, remote model-provider and configurable tool-permission boundaries">
    <a href="{{ '/assets/images/articles/qwen-code-1-preview/agent-provider-permission-boundaries.svg' | relative_url }}">
      <img src="{{ '/assets/images/articles/qwen-code-1-preview/agent-provider-permission-boundaries.svg' | relative_url }}" width="960" height="640" loading="lazy" decoding="async" alt="A developer starts the Qwen Code 1.0 Preview CLI in a local project. Model requests go to the account or provider the developer configures; file and shell actions pass through configurable permission checks, not a proven OS sandbox. Usage statistics are enabled by default in the tagged settings schema and have an opt-out. This is a source-inspected boundary diagram, not a network trace.">
    </a>
  </div>
  <figcaption>LiteBites synthesis of the <a href="https://github.com/QwenLM/qwen-code/releases/tag/v1.0.0-preview">preview release</a>, <a href="https://github.com/QwenLM/qwen-code/blob/v1.0.0-preview/README.md">tagged README</a>, <a href="https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/resource/src/settings/settingsSchema.ts#L648-L670">permission settings</a> and <a href="https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/resource/src/settings/settingsSchema.ts#L1462-L1480">privacy setting</a>. Arrows mark distinct code-level boundaries, not observed traffic. On narrow screens, swipe horizontally or <a href="{{ '/assets/images/articles/qwen-code-1-preview/agent-provider-permission-boundaries.svg' | relative_url }}">open full resolution ↗</a>.</figcaption>
</figure>

## Where the trust decisions sit

A terminal interface does not make model processing local. The [tagged provider choices](https://github.com/QwenLM/qwen-code/blob/v1.0.0-preview/README.md) include account-backed services and custom endpoints, so the destination for project context depends on the provider a user configures. In the [tagged settings schema](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/resource/src/settings/settingsSchema.ts#L648-L670), tool permissions default to `default`; more permissive modes include `accept_edits`, `auto` and `bypass_permissions`. The filesystem [read](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/core/src/tools/filesystem-permissions/filesystem.ts#L1427-L1450) and [write](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/core/src/tools/filesystem-permissions/filesystem.ts#L1660-L1676) checks normally ask before outside-workspace access. These are configurable approval rules, **not evidence of universal operating-system isolation**.

Non-interactive mode has a different wrinkle: [tagged trust code](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/resource/src/settings/projectTrust.ts#L44-L56) treats a headless project as trusted, while an action that still requires `ask` is [denied without an approval handler](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/core/src/permissions/manager/tool-check.ts#L124-L140). Neither “all actions approved” nor “interactive folder trust still applies” describes that combination. The [privacy setting](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/resource/src/settings/settingsSchema.ts#L1462-L1480) enables usage statistics by default; the [telemetry implementation](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/core/src/telemetry/telemetry.ts#L80-L87) recognizes `QWEN_TELEMETRY_DISABLED=1`. This is a source review, not a live traffic audit.

## A sensible preview test

Try the preview in a disposable repository with a provider and permission mode you have deliberately chosen. Ask it to locate one test, make one contained change, and run that test; inspect the diff and every requested action. Then repeat non-interactively only after deciding who can answer permission requests. The [release notes](https://github.com/QwenLM/qwen-code/releases/tag/v1.0.0-preview) supply packages and a workflow, not independent measurements of coding quality, cost, or security. The useful question is whether this particular agent and provider combination fits *your* project under a preview contract—not whether “1.0” beats another model.

## Sources

- [Qwen Team — Qwen Code v1.0.0-preview release, November 11, 2026](https://github.com/QwenLM/qwen-code/releases/tag/v1.0.0-preview)
- [Tag-pinned Qwen Code 1.0 Preview README](https://github.com/QwenLM/qwen-code/blob/v1.0.0-preview/README.md)
- [Tag-pinned Apache-2.0 code LICENSE](https://github.com/QwenLM/qwen-code/blob/v1.0.0-preview/LICENSE)
- [Tag-pinned third-party NOTICE](https://github.com/QwenLM/qwen-code/blob/v1.0.0-preview/NOTICE)
- [Tag-pinned permission and privacy settings schema](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/resource/src/settings/settingsSchema.ts)
- [Tag-pinned filesystem permission checks](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/core/src/tools/filesystem-permissions/filesystem.ts)
- [Tag-pinned headless trust and permission handling](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/resource/src/settings/projectTrust.ts)
- [Tag-pinned usage telemetry implementation](https://github.com/QwenLM/qwen-code/blob/587e3429cabf8cfb7c6be2d774ab63d0f36fe97e/packages/core/src/telemetry/telemetry.ts)
- [Separate Qwen Code v0.27.4 release](https://github.com/QwenLM/qwen-code/releases/tag/v0.27.4)
