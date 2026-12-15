---
id: TASK-1.4
title: Draw on an infinite canvas with pan and zoom
status: To Do
assignee: []
created_date: '2026-12-15T15:57:27Z'
updated_date: '2026-12-15T15:57:33Z'
labels: []
dependencies:
  - TASK-1.2
  - TASK-1.3
references:
  - >-
    https://github.com/android/skills/blob/main/jetpack-compose/ink/ink-app-builder/SKILL.md
  - >-
    https://developer.android.com/develop/ui/compose/touch-input/stylus-input/ink-api-state-preservation
  - >-
    https://developer.android.com/develop/ui/compose/touch-input/stylus-input/advanced-stylus-features
documentation:
  - AGENTS.md
parent_task_id: TASK-1
priority: high
type: feature
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
This is the feature the app exists for: a surface that extends in every direction and feels immediate to write on. It has to work with a stylus, where the hand rests on the screen and fingers move the canvas, and on phones without one, where a finger has to draw.

Notebook pages reuse this surface in a later task. Saving is the next task, so drawings made here may be lost when the app closes.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Writing with a stylus leaves ink, and the canvas can be moved in every direction
- [ ] #2 Pinching zooms around the point between the fingers, within the zoom range set by the spike
- [ ] #3 A "Draw with finger" setting decides whether one finger draws or moves the canvas, and two fingers always move and zoom
- [ ] #4 Resting a palm on the screen while writing with a stylus leaves no ink
- [ ] #5 A stroke drawn at any zoom level appears where the pen touched and keeps its place when the canvas moves or zooms
- [ ] #6 Lifting the pen causes no flicker, gap or double drawing of the stroke
- [ ] #7 Rotating, folding or resizing the window keeps the strokes and the position on the canvas
- [ ] #8 Frame times meet the target set by the spike, at the stroke count set by the spike
- [ ] #9 Automated tests cover stylus and finger routing, and converting between screen and canvas coordinates
<!-- AC:END -->
