---
id: TASK-1.6
title: Add the pen, highlighter, colours and sizes
status: To Do
assignee: []
created_date: '2026-12-15T15:57:44Z'
labels: []
dependencies:
  - TASK-1.5
references:
  - >-
    https://github.com/android/skills/blob/main/jetpack-compose/ink/ink-app-builder/references/drawing-and-brushes.md
  - >-
    https://developer.android.com/reference/kotlin/androidx/compose/material3/HorizontalFloatingToolbar.composable
documentation:
  - AGENTS.md
parent_task_id: TASK-1
priority: medium
type: feature
ordinal: 7000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
One black pen proves the canvas works, but it isn't enough to take notes with. People need to emphasise, colour-code and vary thickness without leaving the canvas, and the controls have to stay out of the way of the drawing.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A floating toolbar switches between pen and highlighter and changes colour and size
- [ ] #2 Each tool keeps its own last colour and size, also after the app restarts
- [ ] #3 Highlighting over ink leaves the ink readable
- [ ] #4 Ink being drawn never appears on top of the toolbar
- [ ] #5 Every toolbar button has a TalkBack label and state, and a touch target of at least 48dp
- [ ] #6 On a phone, in portrait and landscape, the toolbar is reachable and leaves most of the canvas visible
<!-- AC:END -->
