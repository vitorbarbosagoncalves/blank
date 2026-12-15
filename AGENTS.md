# Blank

Blank is an open-source Android app for drawing and handwriting. It has infinite canvases and notebooks with pages, and everything stays on the device. It is designed for tablets with a stylus, and it also has to work on phones with a finger.

`backlog task view TASK-1 --plain` shows the v1 scope, the open decisions and the build order.

The code started as the Android Studio Compose template. A library named below may not be in the project yet, so check `gradle/libs.versions.toml` first.

## Google's guidance

These rules extend the `AGENTS.md` files Google ships with [Now in Android](https://github.com/android/nowinandroid/blob/main/AGENTS.md) and [Androidify](https://github.com/android/androidify/blob/main/AGENTS.md). Follow Google's [architecture recommendations](https://developer.android.com/topic/architecture/recommendations) unless a rule below says otherwise.

Google also publishes [Android skills](https://github.com/android/skills) for specific jobs. Read the matching `SKILL.md` before working in its area, from that repository if it isn't installed:

| Area | Skill |
| --- | --- |
| Canvas, strokes, brushes | `jetpack-compose/ink/ink-app-builder` |
| Screens and back stack | `navigation/navigation-3` |
| Tablets, foldables, keyboards | `jetpack-compose/adaptive` |
| Slow frames, recomposition | `jetpack-compose/jetpack-compose-performance` |
| System bars and insets | `system/edge-to-edge` |
| Test setup | `testing/testing-setup` |

These libraries change faster than model training data. Check an API in the official docs before using it. Appending `.md` to a `developer.android.com` URL returns Markdown.

## Stack

| For | Use | Not |
| --- | --- | --- |
| UI | Jetpack Compose, Material 3 Expressive | XML views, Material 2 |
| Navigation | Navigation 3 (`androidx.navigation3`) | Navigation 2 |
| Drawing | Jetpack Ink (`androidx.ink`) | strokes drawn with `Path` |
| Database | Room 3 (`androidx.room3`) with `BundledSQLiteDriver` | Room 2 (`androidx.room`) |
| Settings | DataStore | `SharedPreferences` |
| Dependency injection | Hilt | Koin, manual containers |
| Code generation | KSP | kapt |
| Async | coroutines and `Flow` | RxJava, LiveData |

- Use stable releases. An alpha or beta needs a Backlog decision first.
- Versions live in `gradle/libs.versions.toml`. Compose versions come from the BOM. The plugin in `settings.gradle.kts` keeps its own version, because Gradle can't read the catalog there.
- The newest versions don't always work together, so build after every bump. In December 2026, Compose 1.13 needed `compileSdk` 37.1, and Hilt 2.61 failed on Kotlin 2.5.0 but worked on 2.4.21.
- The Android Gradle plugin compiles Kotlin itself, so don't add `org.jetbrains.kotlin.android`. The `kotlin` version in the catalog sets the compiler version.
- Ask before adding a closed-source SDK (Firebase, ML Kit, Play services) or the `INTERNET` permission.

## Architecture

- One activity. `MainActivity` sets the theme and hosts `NavDisplay`.
- One Gradle module, `:app`, with packages `data/`, `ink/` and `ui/<screen>/`. Add modules or a domain layer only when a task calls for them.
- A ViewModel exposes a single `uiState` as a `StateFlow` and receives events as function calls. It never holds a `Context` and never sends events back to the UI.
- DAOs and DataStore are only used inside repositories.
- Each screen is two composables: one that gets the ViewModel, and a stateless one that takes state and lambdas. Previews and UI tests use the stateless one.

## Ink and canvas

```text
stylus -> InProgressStrokes -> onStrokesFinished -> Compose state (same frame) -> Canvas
                                                 -> Room, one row per stroke
finger -> camera (pan, zoom) -> shared by the ink being drawn, finished ink and hit tests
```

- There is one drawing surface. A notebook page is a canvas with edges, and an infinite canvas has none. Don't write a second surface for either.
- Strokes are stored in canvas units that don't depend on screen density, pan or zoom. The camera maps them to the screen.
- `InProgressStrokes` needs the screen-to-canvas matrix as `pointerEventToWorldTransform`. Without it, strokes land in the wrong place once the canvas moves.
- `CanvasStrokeRenderer.draw` doesn't apply `strokeToScreenTransform`, it only uses it to keep edges sharp. Apply the camera to the `Canvas` and pass the same matrix.
- `InProgressStrokes` draws with every pointer it receives, fingers included. To pan with a finger, a parent consumes `PointerType.Touch` changes in `PointerEventPass.Initial`. Consuming a later event cancels the stroke in progress, so a second finger can turn a stroke into a pinch.
- Add finished strokes to Compose state inside `onStrokesFinished`, before it returns. If they go through a `Flow` first, the stroke flickers.
- Keep the one `InProgressStrokes` in the composition. To stop it drawing, for example while erasing, give it a null brush. `nextBrush` wins over `defaultBrush`.
- Pass the toolbar's outline as `maskPath`, or ink being drawn shows on top of the toolbar.
- Ink colours belong to the user. Never derive them from the theme or change them in dark mode.

Some sample code in Google's ink skill doesn't fit an infinite canvas:

| The skill's sample | Blank |
| --- | --- |
| Draws with an identity matrix | Uses the camera matrix |
| Keeps all strokes of a drawing in one column and rewrites it after each stroke | Stores one row per stroke and writes only what changed |
| Skips strokes that fail to decode, so the next save deletes them | Keeps the row, opens the rest and reports it |
| Removes `InProgressStrokes` while erasing | Gives it a null brush, because its docs warn against toggling it |

## Data safety

Losing someone's notes is the worst bug this app can have.

- Save each finished stroke, erase and undo as it happens, off the main thread. `onStop` and `onCleared` are too late.
- Store stroke points and brush settings, never bitmaps.
- A schema change ships with a migration and a test for it. Never use `fallbackToDestructiveMigration`. Commit the schemas Room exports to `app/schemas`.

## UI

- `MaterialExpressiveTheme` falls back to a light colour scheme, even in dark mode. Always pass `colorScheme`.
- Floating toolbars, button groups, toggle buttons, the FAB menu and the wide navigation rail are stable in Material 3 1.5. `LoadingIndicator` and `MaterialShapes` are still experimental.
- Lay out by window size, never by device type or orientation, and check every UI change at phone and tablet size.
- Don't set `screenOrientation`, `resizeableActivity` or `configChanges` in the manifest. Large screens ignore the first two at target SDK 37, and `configChanges` hides state that isn't being saved.
- The canvas fills the window and draws behind the system bars. Floating controls stay inside the safe insets.
- Icon-only buttons need a content description, and visible text belongs in `strings.xml`.

## Build and test

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
./gradlew :app:testDebugUnitTest --tests "*.MyTest"
./gradlew :app:lintDebug
./gradlew spotlessCheck   # Kotlin formatting; spotlessApply fixes it
./gradlew :app:connectedDebugAndroidTest   # needs a running device or emulator
```

Run `spotlessApply`, then the build, unit tests, lint and `spotlessCheck` before calling a task done. The formatting rules are in `.editorconfig`. A running Gradle daemon doesn't notice edits to that file, so check them with `./gradlew spotlessCheck --no-daemon --rerun-tasks`.

- Local unit tests can't load Ink's native library, so creating a `Brush` or `Stroke` throws `UnsatisfiedLinkError`. Put those tests in `app/src/androidTest`. Keep camera maths free of Ink types so it can be tested in `app/src/test`.
- UI tests host the stateless screen in a `ComponentActivity`, with the test rules from `androidx.compose.ui.test.junit4.v2`. The older rules are deprecated.
- `performTouchInput` only simulates fingers. To test a stylus, send the view a `MotionEvent` with `TOOL_TYPE_STYLUS`.
- Use fakes instead of mocks.
- Measure frame times and pen latency on a physical tablet with a release build. An emulator is fine for everything else.

## Working here

- Do what the task's acceptance criteria ask for. Report anything else you notice instead of fixing it along the way.
- When fully implemented by AI, add `Co-Authored-By` or "Generated with" lines to commits or pull requests.
- When a change makes a rule or command here wrong, update this file in the same change.

## Backlog.md Workflow

This project uses Backlog.md for task and project management.

**At the beginning of each conversation in this project, run `backlog instructions overview` before answering or taking action. Re-read it only if you have not read it yet in the current conversation.**

Use the overview to decide whether to search, read, create, or update Backlog tasks.

Before task lifecycle actions, read the matching detailed guide:
- `backlog instructions task-creation` before creating or splitting tasks
- `backlog instructions task-execution` before planning, changing status or assignee, adding a plan or implementation notes, or implementing task work
- `backlog instructions task-finalization` before checking acceptance criteria, writing final summaries, or moving tasks to terminal statuses

Use `backlog <command> --help` before running unfamiliar commands. Help shows options, fields, and examples.

Do not edit Backlog task, draft, document, decision, or milestone markdown files directly. Use the `backlog` CLI so metadata, relationships, and history stay consistent.
