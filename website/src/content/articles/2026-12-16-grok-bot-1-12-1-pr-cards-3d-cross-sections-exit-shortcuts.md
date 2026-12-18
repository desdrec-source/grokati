---
title: Grok Bot 1.12.1 adds PR cards, 3D cross-sections, fullscreen exit shortcuts, and team phone call controls
description: Official changelog for Grok Bot 1.12.1 (including 1.12.0) on 16 December 2026 lists pull request cards in chat, 3D viewer cross-sections, configurable fullscreen computer exit shortcuts, team Slack and phone call controls, Ubuntu and blank-machine cloud agents, and voice call and reliability fixes.
pubDate: 2026-12-16
source: grok.com product changelog
sourceUrl: https://grok.com/product/bot/changelog
author: Grokati
draft: false
category: bot
hasVideo: false
---

On 16 December 2026, the Grok Bot changelog published version 1.12.1, titled "PR cards, 3D cross-sections, and exit shortcuts" (which also includes 1.12.0).

## What was announced

Items from the official changelog for 1.12.1:

New:
- **Pull request cards and code blocks**: a pull request link in chat shows a card with its title, status, repository, author, branches, and added and removed lines. Each code block in a reply also gets a Wrap lines control for long lines.
- **3D viewer cross-sections**: in the fullscreen 3D viewer, Cross-section cuts a model along X, Y, or Z so you can look inside it and place a comment pin on the cut face.
- **Fullscreen computer exit shortcuts**: the exit shortcut now shows on the fullscreen computer control bar, and Settings > General > Input lets you choose between double-tap Option or Alt, double-tap Control, or Shift and Escape.
- **Team Bots and Slack**: linking a Slack user to a Grok Bot account emails a notice with an unlink button; a team Bot in Slack can message another team Bot you chat with; and owners and managers can change a team Bot's name, title, description, or picture from Slack. Desktop notifications fire when another person's team Bot replies in your chat, a single-member team can hold Team Bots, and a team Bot can work on its shared computer in its main chat and one-to-one chats as well as continue its owner's private cloud agent chat when the owner types in the app.
- **Admin, billing, and Enterprise controls**: team members whose admin manages billing see usage cards as they approach and reach limits with Request upgrade or Request higher limit, and More usage requested while pending. Team admins get a Phone calls switch (on by default) that stops members' Bots from placing calls, answering the texting line, or registering a caller ID when turned off. Self-serve Grok Business seats on an unconnected team carry weekly included usage per seat. Enterprise team and organisation admins can set desktop local connector modes, the localhost allowlist, and remote triggers, shown as Managed by your organization when inherited from organisation policy.
- **Cloud agents, connectors, and apps**: a Bot can start a cloud agent on Ubuntu or on a blank machine with no repository, with the approval card naming that platform. Cancelling stops a connector sign-in in progress, OAuth or SSO Grok connectors can be removed with Disconnect and Confirm disconnect, server-generated app secrets show on the secrets card with Copy, and you can ask your Bot who can open a published app and whether visitors sign in. API conversations that need connector sign-in receive a private sign-in link marked only for you.
- **Shopping, drafts, security keys, and files**: unbranded products can show a row of similar products, and after an order a Bot can confirm a store's fraud-check email itself. Asking a Bot to toggle drafts shows a confirmation card, messages containing only a hardware security key press ask before sending, expanded Library lists include Show less, and a Bot without a computer can list file names and sizes inside an uploaded zip.

Improved:
- Product search respects a named price range and searches again if you ask for something cheaper, and flight searches can start from a holiday name instead of dates.
- During a voice call, the Bot posts cards, links, and maps in chat alongside its short spoken reply, and speaks updates and errors in the call's language.
- A Bot working on its computer continues if it stops early with time left, and partially finished browser runs can be sent back to keep working.
- Adding another account on a connector starts sign-in immediately, Microsoft connectors ask for a work/school or personal account, and connector cards show descriptions with wrapped lines.
- Publishing security blocks show plain headlines and required steps, secrets cards reuse saved keys and list shared apps, Confirm purchases moves to Settings > Permissions, Ctrl or Cmd+L focuses chat or quotes selected text, and the time zone list is grouped by region.

Fixed and removed:
- Fixes cover voice call redialling, microphone recovery, saved voice persistence, and replying to photos sent during a call; staying signed in across failed session refreshes, reloading Bots after network drops, and account switching; single-send message submission and quoting; Quick Chat and Point and Chat window behaviour on Windows and Mac; and waking the Bot's computer, relaunching Chrome, and newly connected Tailscale hosts.
- Double-clicking a Bot in the sidebar no longer opens a rename box, Bot actions no longer lists Rename Bot (renaming moves to the Details pane), and Lemon has been removed from the mark colour picker.

## Context

This follows Grok Bot 1.11.2 and 1.11.3, both published on 14 December 2026.

## Limits of this report

This brief reports only items listed in the 16 December 2026 Grok Bot changelog entry for 1.12.1. It does not cover behaviour or plan availability beyond the published notes.

## Source

[Grok Bot changelog](https://grok.com/product/bot/changelog)
