---
title: Grok Build adds Mac VMs for Cloud Agents and Android emulator support
description: On 18 December 2026, the official @build account announced that Cloud Agents can now run in parallel across every OS, building iOS apps in Xcode and testing them in the Simulator, with Linux VMs adding nested virtualization for Android emulators.
pubDate: 2026-12-18
source: "@build on X"
sourceUrl: https://x.com/build/status/2133990381687918854
author: Grokati
draft: false
category: build
hasVideo: true
---

On 18 December 2026, the official **@build** account announced that Cloud Agents in Grok Build can now run on Macs.

> We gave Grok Build a Mac.
>
> Cloud Agents can now run in parallel across every OS. They can build iOS apps in Xcode, test them in the Simulator, and record demos for your PRs.

A follow-up reply from **@build** added: "Plus, Linux VMs now support nested virtualization for Android emulators." and linked to the Grok Build news post "Grok Build adds Mac VMs and Android emulator support".

## What was announced

From the **@build** thread and the Grok Build news post:

- **Cloud Agents on macOS (beta)**: agents get their own macOS virtual machines and can handle iOS development end to end. Each VM comes with Xcode and the iOS Simulator preinstalled, and Simulator runs need no Apple account or signing. The agent builds the app, tests its changes in the Simulator, and comes back with screenshots and recordings for the pull request. The same environment handles iPadOS and watchOS apps.
- **Android emulators on Linux**: Linux VMs now support nested virtualization, so Cloud Agents can run full Android emulators with hardware acceleration, reproduce bugs in the emulator with computer use, and verify fixes before opening a pull request. Nested virtualization also works for other tools that need their own virtual machine, such as QEMU, Firecracker microVMs, and Kata Containers.
- **Every OS in parallel**: one prompt to a Grok Build Project can start Cloud Agents across macOS, Linux, and Windows machines, all working in parallel. Work can also start from a phone, a Slack thread, a Linear issue, or a GitHub issue.
- **Availability**: the news post says mobile development in Grok Build is available to all users, in beta. Choose macOS in the agent window for iOS, or turn on nested virtualization in your Linux environment for Android.

## Limits of this report

This brief reports only what the **@build** thread and the linked Grok Build news post say. The news post is dated 17 December 2026, while the @build thread was posted on 18 December 2026. The Grok Build changelog page had no entry for these updates at the time of writing.

## Source

[@build on X](https://x.com/build/status/2133990381687918854)

[Grok Build adds Mac VMs and Android emulator support](https://grok.com/news/grok-build-adds-mac-vms)
