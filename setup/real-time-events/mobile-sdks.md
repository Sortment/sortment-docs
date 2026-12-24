# Install the Android, iOS or Flutter SDK

Use a Sortment SDK to send events from your mobile app. Choose the package for your app framework, then configure it with the publishable key and API host for the intended Sortment workspace.

## Before you start

Have your app developer complete the installation. You need access to the app's source code and to your workspace's SDK setup.

Use a **publishable key** beginning with `srt_pk_`. Never put a secret key or a webhook Authorization token in a mobile app. The [webhook event-source guide](setting-up-event-source.md) describes a separate server-side connection.

Copy the API host from your workspace's SDK setup. Set the SDK's `apiHost` option to that value; a key from one environment should not be paired with another environment's host.

## Choose a package

| App | Package | Version used in this guide |
| --- | --- | --- |
| Native Android | [`com.sortment:sortment-android`](https://central.sonatype.com/artifact/com.sortment/sortment-android/0.2.0) on Maven Central | `0.2.0` |
| Native iOS | [`Sortment/sortment-ios`](https://github.com/Sortment/sortment-ios/tree/0.2.0) with Swift Package Manager | `0.2.0` |
| Flutter for Android or iOS | [`sortment`](https://pub.dev/packages/sortment/versions/0.3.0) on pub.dev | `0.3.0` |

### Android

Make Maven Central available in your project's dependency repositories, then add this dependency to the app module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.sortment:sortment-android:0.2.0")
}
```

Initialize the SDK in your application's `onCreate` method. Import `Sortment` and `SortmentOptions` from `com.sortment.sdk`, then call:

```kotlin
Sortment.init(
    this,
    "YOUR_PUBLISHABLE_KEY",
    SortmentOptions(apiHost = "YOUR_WORKSPACE_API_HOST"),
)
```

Replace both placeholders before running the app. The SDK supports Android API level 21 and later.

### iOS

In Xcode, choose **File → Add Package Dependencies…** and enter:

```text
https://github.com/Sortment/sortment-ios
```

Choose **Up to Next Major Version** starting at `0.2.0` and add the **Sortment** product to your app target. Follow the [iOS SDK guide](https://github.com/Sortment/sortment-ios/blob/0.2.0/README.md) to call `Sortment.start` with your publishable key and `apiHost`. The SDK supports iOS 13 and later.

### Flutter

Add the package to your Flutter app:

```bash
flutter pub add sortment
```

Follow the [Flutter SDK guide](https://pub.dev/packages/sortment/versions/0.3.0) to initialize Flutter's bindings, call `Sortment.start` with your publishable key and `apiHost`, and then run your app.

## Check events and push separately

Build and run your app after installation. Configure consent and identity handling before testing with real users. A successful dependency installation alone does not confirm that events have reached the intended workspace.

Push needs additional setup: the matching FCM or APNs configuration, notification permission and device-token registration. Rich notifications can require platform-specific handling or an iOS notification extension. Follow your SDK's push instructions before testing images or buttons; an editor preview does not confirm how a device will display them.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Android cannot resolve the dependency | Maven Central is configured, and the group, artifact and version match the example. |
| iOS cannot find the package product | The package URL is correct and **Sortment** is added to the app target. |
| Events do not appear in the intended workspace | The publishable key and `apiHost` belong to that workspace, initialization ran, and any pending consent has been resolved. |
| Events work but push does not | Check push credentials, permission, token registration and the platform-specific notification handlers separately. |
