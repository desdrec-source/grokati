---
title: Grok Build adds Windows VMs for cloud agents, custom RBAC roles, and more enterprise updates
description: On 16 December 2026, Grok Build announced that cloud agents can run on Windows virtual machines in beta, alongside enterprise updates including declarative environments, incremental builds, team base configuration, HTTP secrets, agentic settings, a Project API, and custom RBAC roles, live on all paid plans.
pubDate: 2026-12-16
source: "@build on X"
sourceUrl: https://x.com/build/status/2133265886790451230
author: Grokati
draft: false
category: build
hasVideo: true
---

On 16 December 2026, the official **@build** account announced that Grok Build now supports Windows VMs, so Cloud Agents can compile, test, and verify .NET Framework and desktop apps. The same thread listed enterprise updates for Cloud Agents, and Grok Build published a news post titled "Grok Build enterprise updates: Windows VMs, custom RBAC, and more".

> Grok Build now supports Windows VMs: run Cloud Agents to compile, test, and verify .NET Framework and desktop apps.
>
> We also shipped a number of enterprise updates so Cloud Agents can work in more environments and scale securely across your org.

The thread closes with: "These updates are live today on all paid plans."

## What was announced

The news post lists these features, all available from 16 December 2026, with cloud agents on Windows releasing in beta:

- **Cloud agents on Windows (beta)**: cloud agents can run on Windows virtual machines. Until now they only ran on Linux, and each Windows agent now runs on its own Windows VM so it can build and test .NET Framework services and Windows desktop apps. The agent can build the application, run the test suite, and verify the UI with computer use, and several Windows agents can run in parallel. The operating system can be set at agent runtime or in cloud environments.
- **Declarative environments**: environments can be declared as code in `.cursor/environment.json`, with `baseInstall`, `install`, and `start` steps, instead of being saved only as a VM snapshot. Environment changes can be reviewed in pull requests. Existing cloud environments keep working with no migration required.
- **Incremental builds**: when environments are rebuilt in the background, Grok Build resumes from the previous successful build, pulls new commits, and reruns only `install` without repeating `baseInstall`. The post says that on Grok Build's own internal environments, incremental builds ran up to 7x faster than full builds.
- **Team base configuration**: a team or organisation can set a shared base install script once, and every environment inherits that baseline.
- **HTTP secrets**: secret injection keeps credentials off agent machines by giving the agent a placeholder. When a request leaves the VM, an egress proxy swaps the placeholder for the real credential and sends it only to the configured host.
- **Agentic settings**: admins can ask their agent in Grok Build to change team settings, and the agent proposes the change inline for review. Updates always require admin approval and are recorded in the audit log. Sensitive controls such as Privacy Mode and network egress stay off-limits to agents.
- **Project API**: Projects can be configured and managed programmatically, so a Project can be triggered from a ticket, a CI failure, or an internal workflow.
- **Custom RBAC roles**: teams and organisations can create custom roles beyond Admin and Member, starting from a built-in role and choosing which permissions to grant or remove, then assign them in the dashboard, through the API, or in bulk by CSV.

The @build thread groups the updates as security and admin controls (HTTP secrets, custom RBAC roles, declarative environments) and ways to manage Cloud Agents at scale (Project API, team base configuration, incremental builds, agentic settings).

## Limits of this report

This brief reports only what the @build thread and the Grok Build news post say. The Grok Build changelog page still showed "Updated Dec 14, 2026" at the time of writing and had no entry for these updates. The announcement does not give a version number.

## Source

[@build on X](https://x.com/build/status/2133265886790451230)

[Grok Build enterprise updates: Windows VMs, custom RBAC, and more](https://grok.com/news/grok-build-enterprise-updates)
