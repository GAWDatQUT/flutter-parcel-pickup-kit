# Parcel Pickup Face Verification Flutter Dart, a small integration example

> Release a parcel only to the person whose face matches the order.

**Engine:** Flutter plugin, on device  
**Deployment:** Offline on device  
**Language:** Dart  
**SDK repo:** [Face-Recognition-SDK-Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter)

## About the use case

Lockers and counters can use a selfie against the photo taken at order time. Show a clear retry message for poor lighting.

## Files

- `lib/main.dart`
- `lib/checker.dart`
- `pubspec.yaml`

## Run it

1. Run `flutter pub get`.
2. Point the `face_recognition_sdk` path dependency at the plugin.
3. Run `flutter run` on an Android or iOS device.

## How it works

```
Camera  ->  App (Dart)  ->  FaceOnLive engine on device  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Troubleshooting

- **Activation fails.** Licenses are bound to the app ID or bundle ID. Check that the key was issued for this app.
- **UI freezes.** Run engine calls on a background thread, never the main thread.

Released as-is for learning and integration testing. Version history for the engine lives in [Face-Recognition-SDK-Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter).
