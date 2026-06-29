# NosmaiModerationSDK (Android)

On-device content moderation SDK for Android — real-time image, video, and text
moderation (weapons, drugs, cigarettes, alcohol, NSFW, and toxic chat) running
fully offline on the GPU/NPU. No frame or message leaves the device.

## Requirements

- Android 7.0 (API 24)+
- `arm64-v8a` device (the SDK ships arm64 only)
- Kotlin 2.2.0+ (the AAR is published with Kotlin 2.2.0 metadata)
- A Nosmai license key (register your app's package id in the Nosmai portal)

## Installation

1. Download `nosmai-detection.aar` from the [latest release](https://github.com/nosmai/moderation-sdk-android/releases/latest).
2. Drop it into your app module's `libs/` folder (`app/libs/nosmai-detection.aar`; create the folder if it does not exist).
3. Add it to `app/build.gradle.kts`:

```kotlin
android {
    defaultConfig {
        minSdk = 24
        ndk { abiFilters += "arm64-v8a" }   // SDK is arm64-only
    }
}

dependencies {
    implementation(files("libs/nosmai-detection.aar"))

    // Only for the live-camera path (image/video/text do not need these):
    implementation("androidx.camera:camera-core:1.4.2")
    implementation("androidx.camera:camera-camera2:1.4.2")
    implementation("androidx.camera:camera-lifecycle:1.4.2")
    implementation("androidx.camera:camera-view:1.4.2")
}
```

The AAR is self-contained — it bundles the native libraries, the inference
runtime, and all encrypted models. There are no extra model files to add.

For live camera, add `<uses-permission android:name="android.permission.CAMERA" />`
to your `AndroidManifest.xml`.

## Quick start

```kotlin
import com.nosmai.detection.NosmaiSDK
import com.nosmai.detection.NosmaiModel

// Initialize once at app start (off the main thread — the first call verifies
// the license online). Pass the models you need; a model you do not request is
// never loaded.
NosmaiSDK.init(
    context.applicationContext,
    "NOSMAI-XXXX",
    NosmaiModel.OBJECT_DETECTION,
    NosmaiModel.NSFW,
)

// Image moderation
val result = NosmaiSDK.analyzeImage(bitmap)
if (result.isUnsafe) {
    // result.detections (objects) + result.nsfw (NSFW verdict)
}
```

### Real-time camera (CameraX)

```kotlin
NosmaiSDK.startStream(listener)            // receives NosmaiResult callbacks
// from your CameraX ImageAnalysis analyzer:
NosmaiSDK.pushFrame(imageProxy)
// when leaving the screen:
NosmaiSDK.stopStream()
```

### Text moderation

```kotlin
NosmaiSDK.initText(context.applicationContext)
val verdict = NosmaiSDK.moderateText("message to check")
```

## License

Proprietary. See [LICENSE](LICENSE). For licensing inquiries: support@nosmai.com
