---
id: TASK-1.8
title: Build the library
status: To Do
assignee: []
created_date: '2026-12-15T15:57:54Z'
labels: []
dependencies:
  - TASK-1.5
references:
  - https://github.com/android/skills/tree/main/jetpack-compose/adaptive
documentation:
  - AGENTS.md
parent_task_id: TASK-1
priority: high
type: feature
ordinal: 9000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Saved drawings are only useful if people can find them again. The library is the first screen they see and the only place to manage what they have made. It lists infinite canvases now, and notebooks once the notebook task adds them.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The library lists every saved item with its name, type and last edited time, most recent first
- [ ] #2 Creating an infinite canvas gives it a default name and opens it straight away
- [ ] #3 The user can open and rename an item
- [ ] #4 Deleting an item asks for confirmation, then removes the item and its strokes
- [ ] #5 The list is up to date when the user returns from a drawing
- [ ] #6 The list uses the available width on phones, on tablets and in split screen
- [ ] #7 Automated tests cover create, rename, delete and sort order
<!-- AC:END -->
