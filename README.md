# expo-location `motionUsagePermission: false` reproduction

This blank Expo app reproduces an iOS config/native-source mismatch in `expo-location@57.0.13`.

The app does not call any Expo Location motion activity API. Its config sets `motionUsagePermission` to `false`, which removes `NSMotionUsageDescription` during prebuild while the installed ExpoLocation iOS sources still import CoreMotion and reference `CMMotionActivityManager`.

## Reproduce

Requires macOS because the verification uses Apple's `PlistBuddy`.

```sh
npm ci
npx expo prebuild --platform ios --clean --no-install
/usr/libexec/PlistBuddy -c 'Print :NSMotionUsageDescription' ios/*/Info.plist
rg 'CMMotionActivityManager|import CoreMotion' node_modules/expo-location/ios
```

Observed result:

- `PlistBuddy` reports that `NSMotionUsageDescription` does not exist.
- `LocationModule.swift`, `MotionActivityPermissionRequester.swift`, and `MotionActivityStreamer.swift` still import CoreMotion or reference `CMMotionActivityManager`.

The same config/native-source mismatch caused App Store Connect to reject a production archive built with the Expo 57 canary versions listed in [expo/expo#49319](https://github.com/expo/expo/issues/49319). This repository confirms that the mismatch also exists in the current stable packages; its archive has not been submitted to App Store Connect.

## Controls

- Remove `motionUsagePermission` from `app.json` and run prebuild again: Expo's default `NSMotionUsageDescription` is present.
- Replace `false` with a custom string and run prebuild again: the custom purpose string is present.
- Add `NSMotionUsageDescription` through `ios.infoPlist` while leaving the plugin option set to `false`: the plugin removes the manual value.

## Versions

- `expo@57.0.16`
- `expo-location@57.0.13`
- `@expo/config-plugins@57.0.9` (transitive)
- `react-native@0.86.2`

Generated from the current `create-expo-app` blank template with npm.
