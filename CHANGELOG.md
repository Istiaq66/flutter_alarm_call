## 0.3.0

* Import `package:material_ui` instead of the deprecated
  `package:flutter/material.dart`, which raises the minimum Flutter/Dart SDKs
  to 3.47.0/3.13.0.
* Raise the `flutter_local_notifications` floor to `^23.0.4`. Apps need
  `compileSdk` 37, Android Gradle Plugin 9.1.1 and Gradle 9.3.1 or higher.
* Compile the plugin's Android module against API 37, which
  `flutter_local_notifications` 23's `androidx.core` needs.

## 0.2.0

* Raise the `flutter_local_notifications` floor to `^22.3.2` and `timezone` to
  `^0.11.2`, and the minimum Flutter/Dart SDKs to 3.38.1/3.10.0, to track
  their latest stable releases.

## 0.1.0

* Initial release.
* Schedule a call that rings at an exact time, once or daily, with the app
  closed: an alarm-clock notification on the alarm stream, looping until
  answered or timed out.
* Full-screen call screen over the lock screen, with a default
  `AlarmCallScreen` or your own via `AlarmCallOverlay.screenBuilder`.
* Answer and dismiss from the notification or the call screen; a daily
  schedule survives both.
* Permission helpers for notifications, exact alarms and full-screen intents.
