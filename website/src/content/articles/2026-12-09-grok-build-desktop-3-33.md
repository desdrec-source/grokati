---
title: Grok Build Desktop 3.33 adds more languages, chat search, and synced chats
description: Official changelog for Grok Build Desktop 3.33 on 9 December 2026 lists fixes for Stop and long messages, window placement, updates, merge conflicts, Projects, cloud agents, and canvases.
pubDate: 2026-12-09
source: grok.com product changelog
sourceUrl: https://grok.com/product/build/changelog
author: Grokati
draft: false
category: build
hasVideo: false
---

On 9 December 2026, the Grok Build changelog published Grok Build Desktop 3.33.

> Stop halts the agent even while your message is still sending, and pasting or sending a lot of text or code no longer freezes or crashes the app.

## What was announced

Items from the official changelog for Desktop 3.33:

- Stop and long messages work reliably. Stop halts the agent even while your message is still sending, and pasting or sending a lot of text or code no longer freezes or crashes the app.
- App windows reopen where you left them. On Windows and Linux, maximized windows reopen maximized, and windows on a second display stay put after your computer sleeps.
- Updates finish more smoothly. On Windows, Grok Build Desktop restarts on its own after an update. On Linux, updates work on systems missing the FUSE 2 library, and a locked keyring asks you to unlock it only once.
- Changes handles tricky files safely. Files with merge conflicts stay out of Staged and the app asks before you stage one, and files saved in UTF-16 text encoding show line counts and a readable comparison.
- Projects work as expected again. Moving a chat into a Project, or continuing one there, no longer fails with Model Not Available, and the Apps panel shows the files in the Project's repository.
- Code suggestions you accept with Tab are no longer lost when the editor adds a closing bracket for you.
- Typing and searching in other languages works better. On Windows, typing with an input method, such as one for Chinese, no longer triggers shortcuts mid-word, and on macOS, @ and Go to File find names with accented letters.
- Cloud agents open and run where you expect. A Default Environment of Cloud no longer falls back to your computer, image links and files from Windows cloud agents open when clicked, and search in long chats finds older messages.
- Canvases and charts are more dependable. Canvas edits are kept when you reload, Copy Image includes every bar of a chart, and agents creating either no longer get stuck waiting for an approval you couldn't see.
- The terminal follows your Right Click Behavior setting, and right-clicking its scroll bar no longer pastes.
- On Windows, updating, reinstalling, or uninstalling no longer fails with Access Denied when helper programs the app started, such as language servers, are still running.
- Cloud environment setup keeps what you saved and uses the model you picked.
- Switching to a team you manage only through your organization no longer makes every model unavailable (Enterprise).

## Context

The changelog entry is headed More languages, chat search, and synced chats. The listed notes cover language and input method fixes and search in long chats. The notes do not describe a separate chat sync feature in detail.

## Limits of this report

This brief reports only items named in the 9 December 2026 Grok Build changelog entry for Desktop 3.33. It does not invent availability windows, plan restrictions, or behaviour outside the listed notes.

## Source

[Grok Build changelog](https://grok.com/product/build/changelog)
