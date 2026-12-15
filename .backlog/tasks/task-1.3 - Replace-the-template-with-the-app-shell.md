---
id: TASK-1.3
title: Replace the template with the app shell
status: To Do
assignee: []
created_date: '2026-12-15T15:57:21Z'
labels: []
dependencies:
  - TASK-1.1
references:
  - https://developer.android.com/guide/navigation/navigation-3
  - https://github.com/android/skills/tree/main/navigation/navigation-3
  - https://github.com/android/skills/tree/main/system/edge-to-edge
documentation:
  - AGENTS.md
parent_task_id: TASK-1
priority: high
type: feature
ordinal: 4000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The app still shows the Android Studio greeting. The canvas, library and notebook tasks all need a theme, navigation and dependency injection to build on. Setting these up once keeps each task from making its own version.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The app opens on an empty library that tells the user how to start
- [ ] #2 A create button opens an empty canvas screen, and back returns to the library
- [ ] #3 The screen the user was on survives rotation and process death
- [ ] #4 The theme is Material 3 Expressive with dynamic colour, and it follows the system light and dark setting
- [ ] #5 Text and controls stay clear of the status bar, navigation bar and display cutout
- [ ] #6 Both screens have previews at phone and tablet size, in light and dark
- [ ] #7 The template greeting, colours and example tests are gone
<!-- AC:END -->
