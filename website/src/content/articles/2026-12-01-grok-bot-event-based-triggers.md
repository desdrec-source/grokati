---
title: Grok Bot now acts on events instead of schedules
description: Official @bot announcement that Grok Bot routines can trigger immediately on events such as emails, Slack messages, or payments, reducing token use.
pubDate: 2026-12-01
source: "@bot on X"
sourceUrl: https://x.com/bot/status/2127825509849743636
author: Grokati
draft: false
category: bot
hasVideo: true
---

On 1 December 2026, the official **@bot** account announced that Grok Bot now starts work as soon as an event happens rather than checking apps on a schedule.

> Grok Bot now acts as soon as an event happens.
>
> A prospect replies, an invoice gets paid, a teammate Slacks you, and Bot starts work right away instead of checking your apps on a schedule.

## What was announced

From the @bot thread:

- Event-based triggers let Bot wake only when there is work, instead of polling on a timer.
- Examples named: a prospect replies, an invoice is paid, a teammate sends a Slack message.
- Bot only wakes when there is work to do, so it spends fewer tokens. An internal HR intake routine example went from 285 checks a day to 12 runs when new emails arrived, cutting token usage by 94%.
- Event-based triggers are rolling out to all users. Existing routines can be switched by asking Bot.
- Link: https://grok.com/product/bot

Staff member @mattyp explained the change the same day: previously routines were mostly time-based (waking every hour to check), and now Bot can wake for events such as Slack/Teams messages, emails, and tickets. This enables more robust “if this then that” workflows and is more efficient.

Elon Musk reposted the original @bot announcement.

## Context

Grok Bot routines previously relied primarily on scheduled (cron-style) runs. Event triggers build on existing connectors and webhook support.

## Limits of this report

The posts do not list every supported event source, exact rollout completion, pricing impact beyond the token example, or how to configure triggers in the UI beyond “ask Bot.” Only the statements in the official @bot thread and the cited staff post are reported.

## Source

@bot on X: https://x.com/bot/status/2127825509849743636

@mattyp on X: https://x.com/mattyp/status/2127876249452511497
