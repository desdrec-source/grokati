---
title: Grok Bot puts Team Bots to work in Salesforce with the Salesforce connector
description: On 18 December 2026, Grok Bot published "Putting Team Bots to work in Salesforce", describing how Team Bots connected to Salesforce handle call prep, CRM updates, pipeline reviews, and follow-ups in live records, available in beta.
pubDate: 2026-12-18
source: grok.com news
sourceUrl: https://grok.com/news/salesforce-in-grok-bot
author: Grokati
draft: false
category: bot
hasVideo: false
image: "/images/articles/2026-12-18-grok-bot-salesforce-team-bots.png"
imageAlt: "Cover image from the Grok Bot news post showing the Grok Bot app icon connected by a dotted line and a check mark to the Salesforce logo"
---

On 18 December 2026, Grok Bot published a news post titled "Putting Team Bots to work in Salesforce". It describes how, with the Salesforce connector in Grok Bot, sales work can go to a team of SI teammates operating directly in live Salesforce records.

## What was announced

From the official news post:

- **Team Bots for sales jobs**: each Bot owns a distinct sales job, from researching accounts to updating opportunities and drafting follow-ups. They run on a schedule in the background, pass context to one another as deals progress, and bring finished drafts and updates to Slack for approval.
- **One shared Bot, scoped to each rep**: one person configures a Team Bot with the team's files, apps, and 37 prebuilt sales skills, then shares it. Everyone works from the same playbook, and each person's chats stay private. Bot Managers review and approve each new skill before it changes the shared setup.
- **Salesforce permissions**: the Bot works inside existing Salesforce permissions, including profiles, permission sets, sharing rules, and field-level security. In a rep's own chat, the Bot works within that rep's permissions. In a shared Slack channel, each person works through their own Salesforce account. With a shared login, everyone works through one shared account, but only if an admin allows it and a Bot Manager shares it.
- **Examples from X**: the post says account manager John Riordan at X runs a Bot for each of his accounts, and that in one week his Bots logged 15 client meetings from his calendar. It also says Robert Pietsch, Head of Large Customer Sales at X, checks each morning which deals need his attention, and that at X, RevOps uses Bots to merge duplicate records and reassign accounts, while Finance uses them to pull contracts and update billing details.
- **Admin control**: Grok Bot connects through Salesforce's own MCP server, working in live records without copying your org. An admin enables the connector, and each person signs in with their own Salesforce account. On Enterprise, admins can turn on Auto-review to require approval before risky actions run, and Action Recording to log every Salesforce tool call.
- **Availability**: the post says Salesforce in Grok Bot is available in beta.

## Limits of this report

This brief reports only what the Grok Bot news post says. The post does not list pricing or which plans include the Salesforce connector beyond the Enterprise admin controls it mentions.

## Source

[Putting Team Bots to work in Salesforce](https://grok.com/news/salesforce-in-grok-bot)
