---
title: "Grok Build Cloud Agents can now pull in other repositories mid-task and spawn subagents on new target machines"
description: "On 23 December 2026, @build announced that Cloud Agents can pull in additional repositories mid-task and start subagents on new target machines, linking to updated multi-repository access documentation."
pubDate: 2026-12-23
source: "@build on X"
sourceUrl: https://x.com/build/status/2135786803621687596
author: Grokati
draft: false
category: build
hasVideo: false
image: "/images/articles/2026-12-23-grok-build-cloud-agents-multi-repo-subagents.png"
imageAlt: "Diagram from the @build announcement showing a parent Cloud Agent on acme/web-portal (Windows) discovering and cloning acme/docs, acme/ios-app, and acme/android-app, then spawning subagents on macOS for PR #204 and Linux for PR #317"
---

On 23 December 2026, the official **@build** account announced that Grok Build Cloud Agents can now pull in other repositories mid-task and start subagents on new target machines.

> Cloud agents can now pull in other repos mid-task and start subagents on new target machines.
>
> Start work in one repo. When the work requires another, your agent can clone it in or spin up a subagent on its own machine.

A follow-up reply linked to the SpaceXSI documentation page on accessing other repositories from Cloud Agents and Projects.

## What was announced

From the **@build** post, its workflow diagram, and the official repository access documentation:

- **Cross-repository discovery and cloning mid-task**: a Cloud Agent or Project can begin in one repository and environment, discover and clone additional repositories it needs while working, and handle multi-repository changes in a single piece of work without setting up a new environment upfront.
- **Spawning subagents on target machines**: when work spans platforms or services, the parent agent can spin up subagents on their own target machines. The announcement diagram illustrates a parent agent on `acme/web-portal` (Windows) discovering and cloning `acme/docs`, `acme/ios-app`, and `acme/android-app`, then spawning separate subagents on macOS and Linux to open pull requests.
- **Automatic and approval-based access rules**:
  - Repositories are allowed automatically when the user has push access to them.
  - Environments are allowed automatically when the user can use them and they have a name in the Cloud Agents dashboard.
  - Self-hosted machines and pools require user approval in the agent's chat, unless the team enables automatic approval for self-hosted machines in settings.
- **Scope and revocation**: granted access applies to the entire Cloud Agent or Project, including subagents started later, and remains in place until removed from the **Run on** menu next to the chat input in the Agents Window.
- **Security notes**: the documentation emphasises that access is consent, since repositories and environments are allowed automatically, and notes that an agent started on another repository runs that repository's hooks with the machine's git credentials and the environment's secrets.

## Limits of this report

This brief reports only the **@build** announcement from 23 December 2026 and the linked SpaceXSI documentation page. It does not cover pricing, concurrency limits, or plan availability beyond the published materials.

## Source

[@build on X](https://x.com/build/status/2135786803621687596)

[Access other repositories | SpaceXSI Docs](https://docs.grok.com/build/agents-window/cloud-agent/repo-access)
