---
title: Grok Build Desktop 3.35 adds Markdown Preview editing, replies to any block, and a new macOS icon
description: Official changelog for Grok Build Desktop 3.35 on 16 December 2026 lists editing Markdown files in Preview, replying to any code block, diagram, or table, a new macOS app icon, and updates to publishing, secrets, pull requests, SSH, and MCP servers.
pubDate: 2026-12-16
source: grok.com product changelog
sourceUrl: https://grok.com/product/build/changelog
author: Grokati
draft: false
category: build
hasVideo: false
---

On 16 December 2026, the Grok Build changelog published Grok Build Desktop 3.35, headed "Editing in Markdown Preview, replies to any block, and a new macOS icon".

> Edit a local Markdown file right in its Preview, properties included. Front matter shows as a properties table above the body, changes stay unsaved until you save, and Undo works as it does in Source.

## What was announced

New items from the official changelog for Desktop 3.35:

- **Markdown Preview editing**: you can edit a local Markdown file directly in its Preview, including its properties. Front matter shows as a properties table above the body, changes stay unsaved until you save, and Undo works as it does in Source. Markdown files draw equations, task lists use the app's own checkboxes, and a price such as $5 stays plain text.
- **Replies to any block**: hover a code block, diagram, or table and choose Reply to quote just that block, or choose Reply under a finished reply. Quoting an agent's line works in every chat, not only in Projects, and clicking a quote jumps to the message it quotes.
- **Images and the media viewer**: images grow into the media viewer from where they sit when you double-click one in a Markdown file or click one in Markdown Preview or on a task card. Right-clicking an image or video in a diff, the Files tab, or a pull request page offers Add to Chat, Copy Image, and Download.
- **Published app URLs**: an app's owner can change its published URL in Publish Settings. The app asks first, because links to the old address stop working, and says so when a name is taken.
- **Multi-folder workspaces**: you can add and remove folders in a local workspace by right-clicking a workspace or repository section and choosing Edit Workspace, or by using Edit on a multi-folder row in the workspace picker.
- **Port forwarding**: you can choose whether a forwarded port shows a notice, stays silent, or opens in the browser or the preview. A port is announced only when it serves a web page, and forwarded ports have their own Ports submenu in the chat's actions menu.
- **GitLab and Bitbucket**: in a GitLab repository, typing ! in the message box picks one of your merge requests, the way # picks a pull request, and Create Pull Request on a self-hosted GitLab can open the merge request for you. A cloud agent working on a Bitbucket Cloud pull request can follow it, so review comments, approvals, and merges wake the agent, and Bitbucket Data Center pull request links open in the pull request panel.
- **Projects and My Machines**: Run on can start a Project agent on a computer you connected under My Machines. Right-clicking a chat in a Project offers Remove from Project, and dropping a chat onto a Project asks first.
- **Plan and Usage**: Settings > Plan & Usage has an Allow additional usage switch with a monthly spend limit you can edit once it is on, and lists the credit grants on your account with how much of each you have used.
- **New macOS icon**: Grok Build Desktop has a new macOS app icon, which uses Liquid Glass on macOS 26.
- **Team commands**: commands your team adds on its dashboard appear in a local chat's / menu.

Improved items include publishing that tries to fix security review blocks on its own, fewer steps for secrets, a simpler Settings > Appearance, faster Computer Use on macOS, a cloud OS picker that shows each system's logo, faster and clearer SSH connections, clearer voice call status, pull requests that show more at a glance, tidier pictures and videos in chats, easier chat navigation, a more capable message box, broader hooks, MCP servers that restart on their own, an easier-to-scan Customize page, and more of the app in your language. On Teams plans, merging a pull request past a failing rule asks for a reason, and on Enterprise, admins can keep local agents to the remote workspaces their device policy names.

Fixed items cover messages getting through outages and restarts, Stop and queued follow-ups, keyboard focus, cloud agents keeping the model you picked, moving a chat to the cloud, safer worktrees, remote computers over SSH, proxies, MCP connections, limits on what repositories and plugins can do without you, hidden files, the editor's agent host, chat import, Projects, pull request state, chat display, and freezes and crashes. Windows, macOS, and Linux each get platform-specific fixes, and team settings such as turning off personal API keys now apply from the start.

## Context

This follows Grok Build Desktop 3.34, published on 10 December 2026.

## Limits of this report

This brief reports only items listed in the 16 December 2026 Grok Build changelog entry for Desktop 3.35. It does not cover behaviour or plan availability beyond the published notes.

## Source

[Grok Build changelog](https://grok.com/product/build/changelog)
