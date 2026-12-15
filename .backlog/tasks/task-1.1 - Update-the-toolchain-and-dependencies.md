---
id: TASK-1.1
title: Update the toolchain and dependencies
status: Done
assignee:
  - '@claude'
created_date: '2026-12-15T15:57:10Z'
updated_date: '2026-12-15T16:37:55Z'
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
- [x] #1 compileSdk, Kotlin, the Compose BOM and Lifecycle use the versions in the description, or newer stable versions that also build together
- [x] #2 `./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug` passes
- [x] #3 Every version is declared in `gradle/libs.versions.toml`
- [x] #4 A Gradle task checks Kotlin formatting, and the whole project passes it
- [x] #5 `AGENTS.md` matches the result: commands, version limits and the formatting check
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Set Kotlin 2.4.21, Compose BOM 2026.12.00 and Lifecycle 2.11.1 in `gradle/libs.versions.toml`, and compileSdk 37.1 in `app/build.gradle.kts`. Let the Android Gradle plugin install SDK platform 37.1.
2. Run the build, unit tests and lint before touching anything else, so a version problem is not mixed up with a formatting one.
3. Add Spotless with ktlint in the root build file, with both versions in the catalog. Add an `.editorconfig` with the Android Studio code style and the Composable naming exception, so editors and Gradle apply the same rules.
4. Run `spotlessApply` and review what it changes.
5. Prove the check works: it has to fail on a badly formatted file and pass on the project.
6. Update `AGENTS.md` with the formatting commands.
7. Run the full set again, plus the device tests and the release build.

No libraries for later tasks are added here.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Versions in use: Kotlin 2.4.21 (Gradle moved the Kotlin plugin from 2.2.10 to match), Compose BOM 2026.12.00 (Compose 1.13.1, Material 3 1.5.0), Lifecycle 2.11.1, compileSdk 37.1. Gradle installed SDK platform 37.1 on the development machine.

Formatting: Spotless 8.12.0 with ktlint 1.8.0. `spotlessCheck` was tested both ways: it fails on a badly formatted file and on a plain function with a capitalised name, and it fails on the Composable functions when their exception is removed from `.editorconfig`. A running Gradle daemon keeps the old `.editorconfig` in memory, so rule changes need `--no-daemon --rerun-tasks`. `AGENTS.md` mentions this.

Criterion 3 has one exception. `settings.gradle.kts` declares the foojay resolver plugin 1.0.0 itself, because Gradle cannot read the catalog there. Moving it was tried and failed with "Unresolved reference 'libs'". `AGENTS.md` mentions it.

Verified: debug build, release build with R8, unit tests, lint and `spotlessCheck` all pass on a full rerun. The device tests pass on an API 37 emulator, and the app starts without a crash.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Updated Kotlin, the Compose BOM, Lifecycle and compileSdk to the tested versions, and added a Kotlin formatting check with Spotless and ktlint. The rules are in `.editorconfig`, so editors use the same ones.

Template source files only changed in whitespace and in two wildcard test imports. `AGENTS.md` has the new command and the one version that stays outside the catalog.

Verified with the debug and release builds, unit tests, lint, the formatting check, and the device tests on an API 37 emulator.

Remaining lint warnings come from the template code, which the app shell task removes, or suggest newer Kotlin and Gradle versions. Kotlin stays on 2.4.21 until Hilt supports 2.5.
<!-- SECTION:FINAL_SUMMARY:END -->
