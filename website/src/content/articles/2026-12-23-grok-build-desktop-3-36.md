---
title: Grok Build Desktop 3.36 brings Computer Use to Windows, Slack channels in chat, and five new languages
description: Official changelog for Grok Build Desktop 3.36 on 23 December 2026 lists Computer Use on Windows in chats, Slack channel mentions and custom emoji, five new interface languages, full-screen diagrams, rendered HTML files, and cloud agents that wait for required checks.
pubDate: 2026-12-23
source: grok.com product changelog
sourceUrl: https://grok.com/product/build/changelog
author: Grokati
draft: false
category: build
hasVideo: false
---

On 23 December 2026, the Grok Build changelog published Grok Build Desktop 3.36, headed "Computer Use on Windows, Slack channels in chat, and five new languages".

> Computer Use works on Windows in your chats, not only in the editor. Agents can see and control your Windows apps as they do on macOS, typing text in one go, clicking without waiting for the pointer, and sending shortcuts through an app's menus even when it's in the background.

## What was announced

New items from the official changelog for Desktop 3.36:

- **Computer Use on Windows**: agents can see and control Windows apps in chats, not only in the editor. In a cloud chat or Project, typing @ mentions Computer Use when the cloud desktop can be controlled.
- **Slack channels and emoji**: typing # in the message box mentions a Slack channel, found through your Slack plugin, including private channels. Your team's custom Slack emoji can be inserted with :, used as reactions, and are drawn in messages and Slack posts.
- **Five new languages**: Grok Build Desktop now speaks Italian, Dutch, Russian, Turkish and Traditional Chinese, chosen in Settings > General > Language.
- **Full-screen diagrams**: clicking a diagram in a chat, a Markdown file or a plan opens it in the media viewer, where it stays sharp at any zoom and can be annotated, copied as an image or as Markdown, or downloaded as SVG.
- **Rendered HTML files**: HTML files in the Library and cloud artifacts open in Preview with a switch to Source, while HTML files in your workspace open in Source with a switch to Preview.
- **Searching past chats**: local agents can search your other chats on their own, so you can ask about an earlier conversation without mentioning it with @.
- **Waiting for checks**: cloud agents can wait for a branch's required checks to pass on GitHub, Origin and Bitbucket Cloud, and pick the work back up once they are green. If a merge queue drops a pull request you asked the agent to merge, it keeps your go-ahead for 24 hours and tries again once checks pass.
- **Multi-repository changes**: a cloud agent working in several repositories gets a repository picker in the Changes header, and Git actions and Create PR apply to the repository you picked.
- **Pull request search**: Cmd+F (Ctrl+F on Windows and Linux) searches a pull request's Description, Commits, Reviews or Checks tab in place.
- **Hooks approval**: hooks from a repository's hooks file ask before they run unless Run Everything is on, and the approval card shows the file and reveals hidden line breaks, tabs and padding.
- **Published apps**: apps can keep files larger than the 50 MB package limit in an app assets folder, and every public app gets a link preview image for sharing in Slack, X or messaging apps.
- **Triggers pill**: local chats that wait on events or timers show a Triggers pill above the message box, where you can see when each one expires and remove it.

The entry also adds more drag and drop, voice calls that can read and search the plans your agents wrote, and voice calls started from a new, empty chat in the editor.

Improved items include Computer Use that needs fewer steps and lands its clicks, local agent turns that wait and retry for up to 5 minutes when a model provider is at capacity, Private Inference enforced throughout the app on Enterprise, a floating Find bar, GitLab merge requests that show more and merge more reliably, a shared Pull Requests view with List and Board, Projects that show a Needs you chip, lower CPU and memory use on long replies, smoother voice calls at 48 kHz, and better support for self-hosted workers and single-tenant deployments.

Fixed items cover safer agent file edits, chats holding on to their work, typed text surviving a failed send, Computer Use stopping right away, connections on tricky networks, MCP server sign-in, agents being held more tightly to your settings, and untrusted content being able to do less.

## Context

This follows Grok Build Desktop 3.35 (16 December 2026). Grokati published it on 30 December 2026, after the 23 December entry was found on the changelog.

## Limits of this report

This brief reports only items named in the 23 December 2026 Grok Build Desktop changelog entry for 3.36. It does not add availability, plan, or platform details beyond the listed notes.

## Source

[Grok Build changelog](https://grok.com/product/build/changelog)
