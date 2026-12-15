---
id: TASK-1.1
title: Update the toolchain and dependencies
status: To Do
assignee: []
created_date: '2026-12-15T15:57:10Z'
labels: []
dependencies: []
references:
  - https://developer.android.com/build/migrate-to-built-in-kotlin#kgp-version
  - https://github.com/android/cahier/blob/main/app/build.gradle.kts
documentation:
  - AGENTS.md
parent_task_id: TASK-1
priority: high
type: chore
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The project is still the Android Studio template, with Compose BOM 2026.02.01 and Kotlin 2.2.10. Later tasks add Ink, Navigation 3, Room 3 and Hilt, and taking the newest version of everything does not compile.

On 2026-12-15 this set built, ran the unit tests and passed lint together in a scratch copy of the project:

| Part | Version |
| --- | --- |
| AGP / Gradle | 9.5.3 / 9.6.0 |
| compileSdk | 37.1, written as `release(37) { minorApiLevel = 1 }` |
| Kotlin, with the Compose and serialization plugins | 2.4.21 |
| KSP | 2.3.15 |
| Compose BOM | 2026.12.00 (Compose 1.13.1, Material 3 1.5.0) |
| Lifecycle | 2.11.1 |
| Navigation 3 | 1.2.2 |
| Hilt | 2.61, with `androidx.hilt:hilt-lifecycle-viewmodel-compose` 1.4.0 |
| Room | `androidx.room3` 3.0.3, with `androidx.sqlite:sqlite-bundled` 2.7.1 |
| Ink | `androidx.ink` 1.0.0, with `androidx.input:input-motionprediction` 1.0.1 |
| kotlinx.serialization / coroutines | 1.13.0 / 1.11.0 |

Two combinations failed:

- Compose 1.13 does not build against SDK platform 37.0, the only platform installed on the development machine on that date. Platform 37.1 has to be installed first.
- Hilt 2.61 cannot read Kotlin 2.5.0 metadata ("maximum supported version is 2.4.0"). Google's Cahier sample works around it by forcing a newer `kotlin-metadata-jvm`. Kotlin 2.4.21 needs no workaround.

This task updates what the project already uses. Each later task adds its own libraries, starting from the versions above.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 compileSdk, Kotlin, the Compose BOM and Lifecycle use the versions in the description, or newer stable versions that also build together
- [ ] #2 `./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug` passes
- [ ] #3 Every version is declared in `gradle/libs.versions.toml`
- [ ] #4 A Gradle task checks Kotlin formatting, and the whole project passes it
- [ ] #5 `AGENTS.md` matches the result: commands, version limits and the formatting check
<!-- AC:END -->
