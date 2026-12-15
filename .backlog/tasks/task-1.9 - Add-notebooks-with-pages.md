---
id: TASK-1.9
title: Add notebooks with pages
status: To Do
assignee: []
created_date: '2026-12-15T15:57:59Z'
labels: []
dependencies:
  - TASK-1.6
  - TASK-1.7
  - TASK-1.8
documentation:
  - AGENTS.md
parent_task_id: TASK-1
priority: high
type: feature
ordinal: 10000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Some notes belong on pages, such as lectures, meetings and anything meant for printing. A notebook is an ordered list of pages, and a page is the infinite canvas surface with edges. Sharing the surface keeps both kinds of document behaving the same and leaves one implementation to maintain.

Pages are blank A4 portrait in v1. Lines, grids and other sizes are out of scope.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Creating a notebook from the library opens its first page
- [ ] #2 The user can add, reorder and delete pages, and deleting a page asks for confirmation
- [ ] #3 The user can go to the previous and next page, and jump to any page
- [ ] #4 A notebook reopens on the page the user last viewed
- [ ] #5 Ink cannot be drawn outside the page, and panning stops at its edges
- [ ] #6 Pen, highlighter, eraser, undo and redo work on a page as they do on an infinite canvas
- [ ] #7 Automated tests cover page order, page deletion and page edges
<!-- AC:END -->
