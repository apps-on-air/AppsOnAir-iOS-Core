# AppsOnAir-Core

## Overview
AppsOnAir-Core is a native iOS internal pod that provides helper functionalities used by other pods within the AppsOnAir ecosystem.
⭐️ Compatible with Objective-C, Swift, and SwiftUI

## Example

To run the example project, clone the repo, and run `pod install` from the Example directory first.

## Requirements
Minimum deployment target: 15.0 (supports iOS 27 / Xcode 27)

## Installation

AppsOnAir-Core is available through [CocoaPods](https://cocoapods.org). CocoaPods Trunk became
read-only on 2 December 2026, so new versions are published to the
[AppsOnAir specs repo](https://github.com/apps-on-air/cocoapods-specs). Add **both** `source`
lines to the top of your Podfile (once a Podfile declares any `source`, CocoaPods stops adding
Trunk on its own, and your other pods need it), then add the pod:

```ruby
source 'https://github.com/apps-on-air/cocoapods-specs.git'
source 'https://cdn.cocoapods.org/'

pod 'AppsOnAir-Core'
```

Then run `pod install --repo-update`.

## Author
devtools-logicwind, devtools@logicwind.com

## License
AppsOnAir-Core is available under the MIT license. See the LICENSE file for more info.
