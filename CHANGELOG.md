## 1.3.1
* Docs: new versions are published to the AppsOnAir specs repo (CocoaPods Trunk is read-only). Add both `source` lines to your Podfile, see the README. No code changes.

## 1.3.0
* Supports iOS 27 and Xcode 27.
* Minimum iOS version is now 15.0 (Xcode 27 can't build for anything lower).
* Removed the ReachabilitySwift dependency: network monitoring now uses Apple's `NWPathMonitor`. No API changes.

## 1.2.3
* Minor improvements.

## 1.2.2

* Added `deviceId` and `language` to device information
* Added `getDeviceMetadata()` static method returning cheap synchronous device facts (deviceId, language, locale, regionCode, osVersion, platform, timezone, deviceModel, rawDeviceModel, manufacturer, appVersion, buildVersionNumber, themeMode, fontScale, isSimulator, firstInstallTime, installVendor) for SDKs
* Added `rawDeviceModel` — raw hardware identifier (e.g. `iPhone16,1`), also exposed through the ObjC bridge
* Updated device model names — added iPhone 16e and iPhone 17 family, corrected iPad Pro and iPad Air names

## 1.2.1

* Minor improvements and fixes

## 1.2.0

* Added support for Swift Package Manager (SPM)

## 1.1.1

* Minor improvements and fixes

## 1.1.0

* Rename the key from `AppsOnAirAPIKey` to `AppsonairAppId`

## 0.0.6

* Minor improvements and fixes

## 0.0.5

* Minor improvements and fixes

## 0.0.4

* Add XCFramework for enhanced security, Refactored method and overall improvements.

## 0.0.3

* Improvements for React Native platform.

## 0.0.2

* Added support to get basic device information

## 0.0.1

* Initial Release