# fire-message

Send and test Firebase Cloud Messaging (FCM) push notifications from your phone. No terminal, no scripts, no laptop.

**[Get it on the App Store and Google Play →](https://stanimeros.com/projects/fire-message)**

<img src="fastlane/appstoresuite/contact_sheet_en.png" alt="Fire Message screenshots" width="720">

## What it does
- **Many Firebase projects.** Add Dev, Staging and Production, each with its own service account, and switch between them.
- **Full FCM HTTP v1 control.** Title, body, image, custom data, and notification or data-only payloads.
- **Any target.** A single device token, a topic, or a condition that combines topics.
- **History.** Every send is saved with its payload and the server response, so you can duplicate and resend it.
- **Keys stay on the device.** Service account credentials are encrypted locally and sent nowhere except Google's API.

## Run it
Flutter app for iOS and Android.

```sh
printf 'RC_IOS_API_KEY=\nRC_ANDROID_API_KEY=\n' > .env   # RevenueCat keys (paywall)
flutter pub get
flutter run
```

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md): free to read, run, modify and share for non-commercial use.
Commercial use, including publishing it or a derivative to an app store, needs permission:
[hello@stanimeros.com](mailto:hello@stanimeros.com).
