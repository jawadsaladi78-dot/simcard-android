# SIM activation check (Android, Kotlin)

Verifies the buyer during SIM activation. Written in Kotlin, targeting Android.

The customer takes a selfie that is matched to the ID scan before the number goes live.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Build and run

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Gotchas

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Full pipeline

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Only tested on the hardware I had around, so your mileage may vary.
