---
id: TASK-1.2
title: 'Spike: find how many strokes an infinite canvas can handle'
status: To Do
assignee: []
created_date: '2026-12-15T15:57:16Z'
labels: []
dependencies:
  - TASK-1.1
references:
  - >-
    https://developer.android.com/develop/ui/compose/touch-input/stylus-input/ink-api-state-preservation
  - >-
    https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview
  - >-
    https://github.com/android/skills/tree/main/jetpack-compose/jetpack-compose-performance
documentation:
  - AGENTS.md
parent_task_id: TASK-1
priority: high
type: spike
ordinal: 3000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
An infinite canvas puts no natural limit on how much people draw. Google's ink samples redraw every stroke on each frame, and none of them say how that holds up with thousands of strokes on a tablet. If it is too slow, the canvas needs a cached layer, and that changes how the canvas task is built.

Zooming adds two unknowns. `Brush.epsilon` decides how far a stroke can be enlarged before its edges show, and 32-bit coordinates lose precision far from the origin.

An emulator is no use here: frame times and pen latency have to come from a physical tablet.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Frame times while panning and zooming are measured on a physical tablet in a release build, with 1,000, 5,000 and 10,000 strokes
- [ ] #2 Memory use is recorded for the same stroke counts
- [ ] #3 The result recommends a rendering approach and states how many strokes it can show without dropping frames
- [ ] #4 The result gives a zoom range, a `Brush.epsilon` value and a maximum distance from the origin at which strokes still look smooth
- [ ] #5 The findings are recorded as a Backlog decision, and the prototype is not merged
<!-- AC:END -->
