---
id: TASK-1
title: 'Epic: Blank v1 - infinite canvas and notebooks'
status: To Do
assignee: []
created_date: '2026-12-15T15:57:01Z'
updated_date: '2026-12-15T16:22:06Z'
labels:
  - epic
dependencies: []
references:
  - >-
    https://github.com/android/skills/blob/main/jetpack-compose/ink/ink-app-builder/SKILL.md
  - https://github.com/android/cahier
  - https://developer.android.com/topic/architecture/recommendations
  - https://f-droid.org/packages/dev.linwood.butterfly/
documentation:
  - AGENTS.md
priority: high
type: feature
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Why

People who draw or write by hand on an Android tablet have to give something up:

- MyScript Notes (formerly Nebo) is the best one we have used, but its free version stops at five pages per notebook.
- Samsung Notes is free, but its pages only extend downwards. Nothing in it extends in every direction.
- Linwood Butterfly is open source, is on F-Droid and has an infinite canvas. It is a cross-platform Flutter app that also handles images, diagrams and documents, so it is the closest alternative but not a small one.

Blank is the small native option: open an infinite canvas or a notebook and write.

## What v1 is

- Infinite canvases that pan and zoom in every direction.
- Notebooks with ordered A4 pages. A page is the same drawing surface with edges, so there is one implementation.
- Pen, highlighter, eraser, undo and redo, colours and sizes.
- A library to create, open, rename and delete both kinds.
- Stylus first, finger supported. Tablets first, phones supported.
- Everything stays on the device. No account and no network access.

## Not in v1

Handwriting recognition, typed text, shapes, images, PDF import, export, sync, lasso selection, page templates, search and thumbnails. Each one needs its own decision before work starts.

## Defaults chosen while writing this epic

Change these here if they are wrong:

- The app is open source, so closed-source SDKs (Firebase, ML Kit, Play services) stay out.
- Android 12 (API 31) stays the minimum version, as the project was created.
- Pages are blank A4 portrait.
- The eraser removes whole strokes. Erasing part of a stroke needs Ink 1.1, which is still in alpha.

## Open decisions for the owner

- Application ID. `com.example.blank` is a placeholder that Google Play rejects, and the ID can't change after the first release.
- Where to publish: F-Droid, Google Play, GitHub releases or a mix.

The release task needs both. The licence is settled: GPL-3.0-or-later, see decision-1. Engineering rules and the reasons for them are in `AGENTS.md`.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A user can create an infinite canvas and a notebook, write in both, close the app and find everything unchanged after reopening it
- [ ] #2 Every feature works with the device offline, and the app does not request the INTERNET permission
- [ ] #3 Every screen is usable on a phone and a tablet, in portrait, landscape and split screen
- [ ] #4 Panning, zooming and writing stay within the frame time and stroke count recorded by the performance spike
- [ ] #5 Every subtask is done
<!-- AC:END -->
