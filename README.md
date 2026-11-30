PoseTracker is a real-time pose estimation SDK and API for fitness and rehab apps. It runs MoveNet on-device on React Native, iOS, Android and the web. Keypoints are free. An optional API key adds rep counting, joint angles and a form score.

[![npm](https://img.shields.io/npm/v/@pose-tracker/pose-estimation-web-react)](https://www.npmjs.com/package/@pose-tracker/pose-estimation-web-react)

Guide: https://www.posetracker.com/news/javascript-react-pose-estimation-sdk

Docs: https://docs.posetracker.com/web-sdks

React Native: https://www.posetracker.com/news/react-native-pose-estimation-expo

# `@pose-tracker/pose-estimation-web-react`

Thin React wrapper over [`@pose-tracker/pose-estimation-web`](../pose-estimation-web/).
Mirrors RN light naming: `PoseTrackerProvider`, `PoseCamera`, `usePoseTracker`.

```bash
npm install @pose-tracker/pose-estimation-web-react @pose-tracker/pose-estimation-web @tensorflow/tfjs
```

```tsx
import {
  PoseTrackerProvider,
  PoseCamera,
  usePoseTracker,
} from '@pose-tracker/pose-estimation-web-react';

function Screen() {
  usePoseTracker({ onKeypoints: (e) => console.log(e.keypoints.length) });
  return <PoseCamera style={{ height: 480 }} />;
  // Video / image: <PoseCamera source="image" sourceFile={file} />
  // or sourceUrl — see docs/MEDIA_SOURCES.md · https://docs.posetracker.com/media-sources
}

export function App() {
  return (
    <PoseTrackerProvider options={{ model: 'movenet' }}>
      <Screen />
    </PoseTrackerProvider>
  );
}
```

## Several exercises, one call

A tracking call is counted once, on `camera_start` when the camera opens. `startExercise` never counts again. To chain exercises in the same call, keep the camera open and call it again:

```ts
startExercise('squat');
// later, while PoseCamera stays mounted:
startExercise('plank'); // placement + counter restart, no new call
```

Unmounting `PoseCamera`, `stop()` then `start()`, or any new camera open ends the session; the next exercise counts as a new call. Optional pattern, no API change. Docs: https://docs.posetracker.com/reference/features-plans#what-counts-as-one-tracking-call

## External frames (your camera, our data)

Full guide: https://docs.posetracker.com/external-frames

Optional. Skip `<PoseCamera />` and push your own frames. The SDK draws
nothing and returns the same data as the camera flow (keypoints,
posture/placement, counter, form score). See the
[`pose-estimation-web` README](../pose-estimation-web/README.md#external-frames-your-camera-our-data)
for the rules: one frame in flight, small frames, no mixing with the camera.

```tsx
const { warmupExternal, startExercise, processFrame } = usePoseTracker({
  onCounter: (e) => setReps(e.count),
});

await warmupExternal();
startExercise('squat');
const { dropped, pose, events } = await processFrame({
  image: bitmap,
  width: bitmap.width,
  height: bitmap.height,
  timestampMs: performance.now(),
});
```
