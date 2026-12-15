---
id: TASK-1.7
title: Add an eraser, undo and redo
status: To Do
assignee: []
created_date: '2026-12-15T15:57:50Z'
labels: []
dependencies:
  - TASK-1.5
references:
  - >-
    https://github.com/android/skills/blob/main/jetpack-compose/ink/ink-app-builder/references/editing-and-architecture.md
  - https://developer.android.com/jetpack/androidx/releases/ink
documentation:
  - AGENTS.md
parent_task_id: TASK-1
priority: medium
type: feature
ordinal: 8000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Writing by hand means constant small mistakes, so fixing them has to be quick and can't put the rest of the drawing at risk.

In v1 the eraser removes whole strokes. Erasing part of one needs `Stroke.subtract`, which only exists in the Ink 1.1 alpha.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The eraser removes every stroke it touches, at any zoom level, and no others
- [ ] #2 Turning the stylus to its eraser end erases without changing the selected tool, on devices that report it
- [ ] #3 Undo and redo cover drawing and erasing, and one gesture is one step
- [ ] #4 Undone and redone changes are saved, so a reopened drawing shows what the user left
- [ ] #5 Undo history survives rotation and ends when the drawing is closed
- [ ] #6 Ctrl+Z and Ctrl+Shift+Z undo and redo from a hardware keyboard
- [ ] #7 Automated tests cover erasing at different zoom levels, and undo and redo of both drawing and erasing
<!-- AC:END -->
