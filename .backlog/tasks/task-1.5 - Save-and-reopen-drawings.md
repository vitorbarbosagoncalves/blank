---
id: TASK-1.5
title: Save and reopen drawings
status: To Do
assignee: []
created_date: '2026-12-15T15:57:38Z'
labels: []
dependencies:
  - TASK-1.4
references:
  - https://developer.android.com/jetpack/androidx/releases/room3
  - https://developer.android.com/kotlin/multiplatform/sqlite
  - >-
    https://github.com/android/skills/blob/main/jetpack-compose/ink/ink-app-builder/references/persistence-and-advanced.md
documentation:
  - AGENTS.md
parent_task_id: TASK-1
priority: high
type: feature
ordinal: 6000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
People stop trusting a notes app the first time it loses something. An infinite canvas can hold thousands of strokes, so saving can't rewrite the whole drawing after each one. Google's ink skill does that, and it also skips any stroke it can't read, which the next save then deletes. `AGENTS.md` lists what Blank does differently.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A finished stroke is still there after the app is force-stopped one second later
- [ ] #2 A reopened drawing looks the same as before: colours, sizes, brushes, stroke order, position and zoom
- [ ] #3 Saving one stroke takes about as long in a drawing with 10,000 strokes as in one with 10
- [ ] #4 A stroke that cannot be read stays in the database, the rest of the drawing still opens, and the user is told
- [ ] #5 The database schema is exported to the project, so later versions can test their migrations
- [ ] #6 Automated tests cover saving, reopening and an unreadable stroke
<!-- AC:END -->
