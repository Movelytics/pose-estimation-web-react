# Changelog

## [0.3.10] — 2026-12-04

### Changed

- Depends on `@pose-tracker/pose-estimation-web@0.3.10` (PoseTrackerNet: smoothing that follows moving joints more closely).

## [0.3.9] — 2026-12-01

### Changed

- Depends on `@pose-tracker/pose-estimation-web@0.3.9`, which adds the optional pose model PoseTrackerNet (`model: 'posetrackernet'`, 39 keypoints; `'posetrackernet-ultra'` for the larger size). MoveNet stays the default; nothing changes for apps that do not select it.

## [0.3.8] — 2026-10-16

### Changed

- Depends on `@pose-tracker/pose-estimation-web@0.3.8`.

### Documented

- Several exercises in one tracking call: call `startExercise` again from `usePoseTracker` while `PoseCamera` stays mounted. Same call, placement and counter restart. Unmounting `PoseCamera` or `stop()` / `start()` counts a new call. No API change.

## [0.3.7] — 2026-10-09

### Changed

- Depends on `@pose-tracker/pose-estimation-web@0.3.7` (Freemium watermark links to posetracker.com).

## [0.3.6] — 2026-10-02

### Added

- `warmupExternal()` and `processFrame()` on `usePoseTracker`, for a camera the app already owns.

### Changed

- Depends on `@pose-tracker/pose-estimation-web@0.3.6`.

## [0.3.5] — 2026-10-01

### Changed

- Depends on `@pose-tracker/pose-estimation-web@0.3.5`.

## [0.3.4] — 2026-09-29

### Changed

- Depends on `@pose-tracker/pose-estimation-web@0.3.4`.

## [0.3.3] — 2026-09-29

### Changed

- Depends on `@pose-tracker/pose-estimation-web@0.3.3` (same analysis, grade E, and back-flexibility contract).

## [0.3.1] — 2026-09-08

### Changed

- Depends on `@pose-tracker/pose-estimation-web@0.3.1`.
- Provider `engine` default is V4 (catalog squat still needs explicit `engine: 'v4'`).

## [0.3.0] — 2026-08-26

### Added

- `engine?: 'v3' | 'v4'` on `PoseTrackerProvider` (default `'v3'`).
- Re-exports `EngineChannel`, `V4_ONLY_EXERCISE_IDS`, `normalizeEngineChannel`, `requiresEngineV4`.
- Depends on `@pose-tracker/pose-estimation-web@0.3.0`.

## [0.2.0] — 2026-08

Thin React wrapper over `@pose-tracker/pose-estimation-web`.
