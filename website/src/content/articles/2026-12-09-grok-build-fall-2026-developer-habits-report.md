---
title: Grok Build publishes its Fall 2026 Developer Habits Report
description: The official Grok Build account shared its Fall 2026 Developer Habits Report on X on 9 December 2026, finding that developers are running several agents at once, handing agents larger units of work, and delegating more work to cloud agents.
pubDate: 2026-12-09
source: "@build on X"
sourceUrl: https://x.com/build/status/2130758567326261450
author: Grokati
draft: false
category: build
hasVideo: false
image: "/images/articles/2026-12-09-grok-build-fall-2026-developer-habits-report.jpg"
imageAlt: "Chart image from the @build post on the Fall 2026 Developer Habits Report"
---

On 9 December 2026, the official **@build** account published its Fall 2026 Developer Habits Report in a five-post thread on X.

> Our Fall 2026 Developer Habits Report is out.
>
> Developers are shifting from single-threaded prompting to directing multiple agents at once. 35% of developers are running 2+ conversations and cloud agent volume is up 70x+ since Nov 2025.

The report is the second edition, following a first Developer Habits Report in Spring. It is based on aggregated Grok Build product and engineering data through 25 October 2026, and groups its findings into five changes.

## 1. Developers become orchestrators

- On the sampled day, 34.5% of active agent users ran at least two conversations at once, 9.5% ran at least three, and 1.6% kept five or more in motion. The opening post rounds the first figure to 35%.
- The share of Write Code conversations completed with a single user message rose from 23.2% in January 2026 to 66.5% in October 2026. The report notes that part of the increase reflects the growth of interfaces such as the CLI and SDK, where one-shot requests are more common by design.
- Combined weekly cancellations, rejections, and restores fell from 24.7 events per 100 prompts in early September 2025 to 4.4 in mid-October 2026.
- Code review appeared in 30.1% of labelled conversations in October 2026, compared with 15.8% in February 2026, and data analysis more than doubled from 7.0% to 15.8%. Bug fixing and debugging fell from 62.2% to 40.9%, and refactoring from 30.9% to 11.1%.

## 2. The unit of work keeps growing

From the thread:

> The unit of work is growing: PRs are larger and touch more files, 43% of agent requests take 5+ model calls, and runs with 50+ calls more than tripled from Feb to Sept.

From the report:

- During 2026, the share of merged human-authored pull requests changing 10 lines or fewer fell from 26.5% to 12.3%. Pull requests changing 201 to 1,000 lines rose from 20.9% to 30.5%, and changes of 1,000 lines or more rose to 18.4%.
- Between June 2025 and October 2026, the median number of files touched per merged pull request doubled from 3 to 6. The 90th percentile rose from 17 to 30, and the 99th percentile from 110 to 184.
- 75.8% of agent requests include at least two model calls, and 42.7% include five or more.
- Comparing the 28 days ending 25 October with the 28 days ending 17 February, the share of requests with 25 to 49 model calls nearly doubled (1.97 times), and the share with at least 50 calls more than tripled (3.58 times).

## 3. Autonomy is arriving

From the thread:

> Autonomous work is expanding: Agent-led requests are nearly twice as likely as human-led requests to pass 30 minutes (2.7% vs. 1.4%), and cloud agents are 3.0x as likely as attended requests to reach 100+ tool calls.

From the report:

- By September 2026, monthly cloud agent request volume was nearly 70 times its November 2025 level. The report withholds the underlying delegated request volumes and shows only the shape of the series.
- In September 2026, 19.6% of agent-led requests ran for five minutes or more, compared with 14.0% of human-led requests.
- Compared with attended requests, cloud agent requests are 1.1 times as likely to make 10 or more tool calls, 1.8 times as likely to reach 50 or more, and 3.0 times as likely to reach 100 or more.
- At the 99th percentile, an agent-led request makes 59 times as many tool calls as the median agent-led request (295 against 5), compared with 27.6 times for human-led requests (138 against 5).

## 4. Developers optimise multi-model portfolios

From the thread:

> Multi-model is the default: Developers match models to languages and tasks, with median request costs ranging from under $0.25 to over $1.50.

From the report:

- Model choice varies by programming language. The report says Sol and Opus index strongly in Go and Python, while Grok over-indexes across PHP, Dart, Vue, and C#.
- Model choice also varies by task. Fable over-indexes in scripting (1.72 times), DevOps (1.27 times), and new features (1.25 times), while Grok stands out in code review (1.68 times).
- At public API list prices, the median cost of a typical agent request ranges from $0.25 for Grok 4.5 to $1.69 for Fable 5, nearly a sevenfold spread across frontier models.

| Model | Median USD per agent request |
| --- | --- |
| Fable 5 | $1.69 |
| Fable 5.1 | $1.43 |
| Opus 5 | $1.13 |
| Opus 4.8 | $0.69 |
| Gemini 4 Carbon | $0.64 |
| Opus 5.5 | $0.57 |
| Sol | $0.48 |
| Grok 4.7 | $0.43 |
| Grok 4.6 | $0.35 |
| Gemini 4 Neon | $0.30 |
| Grok 4.5 | $0.25 |

## 5. The frontier previews the future

From the thread:

> Frontier users stack capabilities: The top 1% power users are nearly 6x more likely than median users to combine 3+ advanced features (subagents, skills, MCP, Plan Mode).

From the report, comparing the top 1% of token users with developers near the median on 19 October:

| Feature | Top 1% | Median band |
| --- | --- | --- |
| Skills | 91.9% | 35.9% |
| Subagents | 85.2% | 41.7% |
| MCP | 93.4% | 55.6% |

- 97.4% of the top 1% used at least one of Skills, Subagents, MCP, or Plan Mode on the sampled day, compared with 64.8% of median users.
- 46.9% of the top 1% combined at least three of those features, compared with 8.2% of median users, which the report puts at 5.7 times as common.

## Methodology

The report uses aggregated Grok Build data through 25 October 2026, including agent sessions, conversation classifications, merged pull requests, cloud and SDK runs, explicit model selections, and feature adoption. Metrics are reported in aggregate and exclude internal team activity. The report does not include data that users under Privacy Mode have chosen to opt out from. Because Gemini 4 Neon and Gemini 4 Carbon launched after 25 October, their median request costs are measured from 18 to 30 November 2026, with Gemini 4 Carbon priced at its 1 December 2026 list price.

## Limits of this report

This brief reports only what the @build thread and the linked report page state. Figures from the report are quoted as published, including where the thread rounds them.

## Source

[@build thread on X](https://x.com/build/status/2130758567326261450)

[Fall 2026 Developer Habits Report](https://grok.com/data/developer-habits/fall-2026)
