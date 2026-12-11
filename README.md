# Gym check-in in Android

Here is a Android project in Kotlin that handles this case. Lets members check in at the turnstile with their face.

Member looks at the camera, turnstile gets a result in about a second.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Things to know

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

I tested this on a couple of devices only. Your results may differ.
