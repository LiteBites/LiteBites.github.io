---
layout: article
title: "Claude Duet Leaves Preview: A Proactive Agent With an Approval Boundary"
short_title: "Claude Duet Leaves Preview"
date: 2026-12-11
type: "Article Bite"
read_time: "3 min read"
source_name: "Anthropic"
source_url: "https://claude.com/resources/articles/claude-duet-waitlist-lifted"
source_published: 2026-12-10
last_reviewed: 2026-12-11
tags:
  - AI Agents
  - Agent Safety
  - Business Tools
summary: "Claude Duet is out of research preview, combining background work across connected apps with task visibility, user approvals, and limits worth checking before adoption."
additional_sources:
  - name: "Claude Duet research-preview changelog"
    url: "https://claude.com/changelog/claude-duet-research-preview"
  - name: "Claude Duet product page"
    url: "https://claude.com/product/claude-duet"
  - name: "Get started with Claude Duet"
    url: "https://support.claude.com/en/articles/17631495-get-started-with-claude-duet"
  - name: "Claude Duet safety, privacy, and security"
    url: "https://claude.com/resources/articles/claude-duet-safety-privacy-and-security"
---

Claude Duet has a different default posture from a chat window: it checks your connected work, proposes what needs attention, and may keep working when you close the app. That makes the interesting question less *what can it answer?* than *what will it do without asking?*

## From waitlist to working app

Anthropic [opened Duet as a waitlisted research preview on October 21](https://claude.com/changelog/claude-duet-research-preview). Its [December 10 release](https://claude.com/resources/articles/claude-duet-waitlist-lifted) removes the waitlist for eligible Pro, Max, Ultra, and Team subscribers in supported countries. It runs on iOS, Android, Mac, and the web. Team owners can enable it now; otherwise it is scheduled to turn on December 17, subject to organization settings and exceptions. Enterprise access is a private beta by request. The EEA, UK, and Switzerland are excluded for now; eligibility depends on the paid plan's billing country.

The release is not a new Claude model. Duet is a separate app that uses Claude Opus 5.5 by default and brings together the memory, skills, and connectors already in a user's Claude account. Anthropic says it checks connected apps periodically, sends a morning brief, drafts work, and follows up as tasks progress. Its cloud computer and browser let it continue after the app closes; users can take over the browser for a step and hand it back. On Mac, computer use and access to selected files require opting in.

Anthropic's [morning-brief UI image](https://claude.com/static/duet/phone-0.png) shows four suggested tasks, two awaiting the user's input. Its [Duet product page](https://claude.com/product/claude-duet) explains the workflow, and the [official teaser video](https://www.youtube.com/watch?v=EGV79NQS7O0) shows it in motion.

## The approval line is configurable—not absolute

The new Tasks tab collects active work, saved tasks, and history, while channels separate conversations. The [help documentation](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) says users initiate app connections, can disconnect them, and can set standing rules. Duet is *designed* to ask before consequential actions such as sending an email or making a payment. But it may save a draft or add a guest-free calendar event without asking; scheduled routines do not always prompt first. An automatic safety check is another boundary, not a guarantee that every action is harmless.

Browser handoff needs particular care. Anthropic says the secure sign-in form is designed to keep typed credentials out of Duet's chat. Once a user hands browser control back, however, Duet can read page content—including unsubmitted text—and use retained sign-ins. The browser tries to mask sensitive fields, but [Anthropic warns it may miss some](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet). Sign out of accounts you do not want it to use, and clear sensitive forms before handing control back. Disconnecting an app blocks future access, not information already read into tasks or memory.

## A practical first trial

Duet has no separate surcharge on those paid plans, but it shares their usage limits with Claude and Claude Code. Background briefs and check-ins count toward the weekly limit; larger delegated jobs can use more. Periodic checks may miss urgent updates, and [Anthropic cautions](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) that Duet can misread threads or priorities. Prompt-injection defenses also are not perfect when it reads email or web pages.

Start with a low-risk workflow: connect one work app, ask for a meeting brief or draft, and inspect what appears in Tasks and what actually requires approval. Review the draft before anything is sent, and check the permissions and standing rules before broadening access. The promise is less administrative overhead; the test is whether the agent's initiative stays inside boundaries you can understand and correct.

## Sources

- [Work has a new rhythm with Claude Duet — Anthropic, December 10, 2026](https://claude.com/resources/articles/claude-duet-waitlist-lifted)
- [Claude Duet research preview — Anthropic, October 21, 2026](https://claude.com/changelog/claude-duet-research-preview)
- [Claude Duet product page and original UI image — Anthropic](https://claude.com/product/claude-duet)
- [Get started with Claude Duet — Claude Help Center](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)
- [Claude Duet safety, privacy, and security — Anthropic](https://claude.com/resources/articles/claude-duet-safety-privacy-and-security)
- [Claude Duet official teaser video — Claude](https://www.youtube.com/watch?v=EGV79NQS7O0)
