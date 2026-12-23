---
title: Two engineers build Grok Build's Android app in a month with 6,806 agent-merged PRs
description: On 22 December 2026, @build published a technical report detailing how two engineers used seven Grok Build Projects to build the Grok Build Android app in one month, merging 6,806 pull requests.
pubDate: 2026-12-22
source: "@build on X"
sourceUrl: https://x.com/build/status/2135497703597772862
author: Grokati
draft: false
category: build
hasVideo: false
image: "/images/articles/2026-12-22-grok-build-android-app-6806-prs.png"
imageAlt: "Grok Build News chart titled Grok Build Android showing 6,806 cumulative PRs merged from Day 1 through Day 30"
---

On 22 December 2026, the official **@build** account published a technical report on how two engineers built Grok Build's Android companion app in one month using Grok Build Projects.

> Two engineers built our Android app in one month with Grok Build Projects.
>
> They ran seven Projects like engineering teams, each owning one area. Agents merged 6,806 PRs. Each passed CI, review by a separate agent, and a test in the running app.
>
> Here's how they did it:

## What was announced

From the **@build** post and the Grok Build News engineering write-up:

- **Scale and pace**: two engineers and seven coordinated Grok Build Projects merged 6,806 pull requests over one month, averaging roughly 220 PRs per day. One engineer focused on product direction and the software factory, while the other owned architecture and guardrails.
- **Seven specialised Projects**: each Project owned a distinct folder or system and communicated across boundaries via Project-to-Project messaging rather than editing another Project's code:
  - **Requirements & Parity**: tracked feature parity against iOS, desktop, and web, allocated work, and coordinated merge gates.
  - **Two Android Dev Projects**: owned feature areas including the design system, subscriptions, source control, and core chat features.
  - **iOS Dev**: answered ground-truth questions about iOS behaviour and updated iOS when product behaviour changed.
  - **Android VMs**: managed the self-hosted emulator pool and VM images with warm Bazel caches and test accounts.
  - **In-App Purchase Health**: ran real purchase tests on physical phones and compared results across clients.
  - **Mobile Releases**: handled builds, release operations, CI jobs, and the Google Play Store listing.
- **Worker concurrency and schedules**: Projects averaged 5 to 20 active workers at any given time, with one Android Dev Project peaking at 500. Around 17% of commits landed between midnight and 6 AM Pacific via event-driven wakes and schedules.
- **Shared merge gates and build guardrails**: every PR had to pass CI, Bugbot, a review bot check at the final commit, a cold read, and a test in the running app. Rules were encoded directly into Bazel build rules, compiler visibility, API contracts, and lint checks rather than prose instructions alone.

## Limits of this report

This brief summarises the **@build** announcement and the published Grok Build News report from 22 December 2026. It does not independently audit the Android codebase or benchmark build costs beyond the figures reported by the team.

## Source

[@build on X](https://x.com/build/status/2135497703597772862)

[Bringing order to agents: 6,806 PRs in a month for Android](https://grok.com/news/how-we-built-grok-android)
