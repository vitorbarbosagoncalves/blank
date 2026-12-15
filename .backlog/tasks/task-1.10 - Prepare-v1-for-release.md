---
id: TASK-1.10
title: Prepare v1 for release
status: To Do
assignee: []
created_date: '2026-12-15T15:58:05Z'
labels: []
dependencies:
  - TASK-1.9
references:
  - https://developer.android.com/developer-verification
  - https://developer.android.com/build/configure-app-module
  - https://developer.android.com/identity/data/autobackup
  - https://developer.android.com/topic/performance/baselineprofiles/overview
documentation:
  - AGENTS.md
parent_task_id: TASK-1
priority: medium
type: chore
ordinal: 11000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Some choices belong to the owner and can't be undone later. The application ID is fixed from the first release, and Google Play rejects `com.example`. The licence decides who can reuse the code.

The publishing channel has a deadline attached. Android's developer verification started on 30 September 2026 in Brazil, Indonesia, Singapore and Thailand and goes worldwide in 2027 for every app on certified devices, so it also affects F-Droid and GitHub releases. Without it, people have to go through an extra flow to install the app.

Blank keeps everything on one device, and Android's automatic backup stops once an app's data passes 25 MB. Someone who draws a lot will get there.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The application ID, licence and publishing channels are recorded as Backlog decisions and applied to the project
- [ ] #2 The app has its own icon, and its name reads "Blank"
- [ ] #3 The release build, with R8 on, can draw, save, reopen and erase on a physical device
- [ ] #4 A baseline profile covers cold start and opening a drawing
- [ ] #5 What happens to notes past Android's 25 MB backup limit is a recorded decision
- [ ] #6 Every screen has been checked with TalkBack, 200% font size, and light and dark themes
- [ ] #7 `README.md` says what Blank is, how to build it and what its licence is
<!-- AC:END -->
