# NOTE: This document represents a future release and should not be relied upon until this message is removed and the release has been published

**Contents**

- [React Native 0.63](#react-native-063)
  * [Upgrading to RN 0.63](#upgrading-to-rn-063)
- [React Native Navigation v6](#react-native-navigation-v6)
- [React Native Permissions v2](#react-native-permissions-v2)
  * [1. Update Dependency](#1-update-dependency)
  * [2. Add New Config Property](#2-add-new-config-property)
  * [3. Remove Duplicate Usage Descriptions](#3-remove-duplicate-usage-descriptions)
  * [4. Update Code](#4-update-code)
- [TypeScript 4](#typescript-4)
- [Tcomb Form Deprecations](#tcomb-form-deprecations)
- [Fastlane Updates](#fastlane-updates)
- [SSL Certificate Pinning](#ssl-certificate-pinning)

# React Native 0.63

Flagship 10 upgrades React Native from 0.62 to 0.63. This upgrade introduces several new features, but unlike the upgrade from 0.59 to 0.60, does not require substantial changes to projects that use Flagship. Some highlights:

* Android SDK targets API 29
* LogBox: brand new interface to display errors and warnings in development
* New Pressable component
* Native system colors exposed to RN

The full blog post can be found here: https://reactnative.dev/blog/2020/07/06/version-0.63

## Upgrading to RN 0.63

**To support RN 0.63 and its dependencies, please update your project's dependencies to the following where applicable:**

* "typescript": "^4.0.2"
* "@babel/core": "~7.8.4"
* "react": "^16.13.1"
* "react-native": "^0.63.2"
* "@react-native-community/cli-platform-android": "^4.7.0"
* "@react-native-community/cli-platform-ios": "^4.7.0"
* "@react-native-community/cli": "^4.7.0"
* "@types/react-native": "^0.63.18"
* "babel-jest": "^25.1.0"
* "babel-loader": "~8.0.6"
* "jest": "^25.1.0"
* "metro-react-native-babel-preset": "^0.59.0"
* "react-native-web": "^0.13.12"

**You should remove the following dependency from your project:**
* "@babel/runtime": "~7.5.5"

# React Native Navigation v6

Flagship 10 upgrades React Native Navigation from v4 to v6; this is required to support iOS 14. The upgrade is mainly behind-the-scenes; you'll likely only need to upgrade your dependency to support this version:

```
"react-native-navigation": "^6.0.0"
```

Version 5 includes some minor breaking changes to the API: https://github.com/wix/react-native-navigation/blob/master/CHANGELOG.md#breaking-changes-1

For a full list of changes, please refer to their changelog: https://github.com/wix/react-native-navigation/blob/master/CHANGELOG.md

# React Native Permissions v2

Version 1 of React Native Permissions includes every iOS permission out of the box, requiring you to add usage descriptions for each permission even if you don't use it. Version 2 breaks permissions into separate pods, allowing you to only support permissions you actually wish to use in the app. Flagship 10 adds support for permissions v2 and also provides helpers to add the appropriate pods, usage descriptions, and Android Manifest permissions.

## 1. Update Dependency

Update your react-native-permissions dependency in package.json to the latest available version of v2:

```
"react-native-permissions": "^2.0.0"
```

You can remove the dependency for `@types/react-native-permissions` as the TypeScript definitions are now contained within the main package.

## 2. Add New Config Property

Flagship adds a new config property called "permissions". An example of the format is as follows:

```
"permissions": {
  "ios": {
    LOCATION_WHEN_IN_USE: "Usage description for location when in use",
    REMINDERS: "Usage description for reminders"
  }
  "android": [
    ACCESS_FINE_LOCATION,
    CAMERA
  ]
}
```

The full list of permissions keys available for iOS and Android is as follows:

**iOS**

```
APP_TRACKING_TRANSPARENCY
BLUETOOTH_PERIPHERAL
CALENDARS
CAMERA
CONTACTS
FACE_ID
LOCATION_ALWAYS
LOCATION_WHEN_IN_USE
MEDIA_LIBRARY
MICROPHONE
MOTION
NOTIFICATIONS
PHOTO_LIBRARY
REMINDERS
SIRI
SPEECH_RECOGNITION
STOREKIT
```

**Android**

```
ACCEPT_HANDOVER
ACCESS_BACKGROUND_LOCATION
ACCESS_COARSE_LOCATION
ACCESS_FINE_LOCATION
ACTIVITY_RECOGNITION
ADD_VOICEMAIL
ANSWER_PHONE_CALLS
BODY_SENSORS
CALL_PHONE
CAMERA
GET_ACCOUNTS
PROCESS_OUTGOING_CALLS
READ_CALENDAR
READ_CALL_LOG
READ_CONTACTS
READ_EXTERNAL_STORAGE
READ_PHONE_NUMBERS
READ_PHONE_STATE
READ_SMS
RECEIVE_MMS
RECEIVE_SMS
RECEIVE_WAP_PUSH
RECORD_AUDIO
SEND_SMS
USE_SIP
WRITE_CALENDAR
WRITE_CALL_LOG
WRITE_CONTACTS
WRITE_EXTERNAL_STORAGE
```

## 3. Remove Duplicate Usage Descriptions

Review your configuration files for instances of `usageDescriptionIOS`. Remove any entries for permission-related values such as `NSAppleMusicUsageDescription` and `NSCameraUsageDescription` as these will be added automatically by Flagship when you opt-into these permissions via the `permissions` config.

Permissions v2 automatically handles the following usage description types:

```
NSAppleMusicUsageDescription
NSBluetoothAlwaysUsageDescription
NSBluetoothPeripheralUsageDescription
NSCalendarsUsageDescription
NSCameraUsageDescription
NSContactsUsageDescription
NSFaceIDUsageDescription
NSLocationAlwaysAndWhenInUseUsageDescription
NSLocationAlwaysUsageDescription
NSLocationWhenInUseUsageDescription
NSMicrophoneUsageDescription
NSMotionUsageDescription
NSPhotoLibraryUsageDescription
NSRemindersUsageDescription
NSSpeechRecognitionUsageDescription
NSSiriUsageDescription
NSUserTrackingUsageDescription
```

## 4. Update Code

Permissions v2 has an updated API which is described in their README: https://github.com/react-native-community/react-native-permissions#api

Note that you must now request/check iOS and Android permissions separately. Also note that they updated the constants for the return values, including removing `UKNOWKN`. In v2, `UNAVAILABLE` means that the user's device doesn't support the permission, `DENIED` means that the permission is not enabled but can be requested, `GRANTED` means that a permission has been enabled, and `BLOCKED` means that a user has to manually re-enable the permission in their settings.

# TypeScript 4

Flagship 10 upgrades TypeScript to version 4. You can view the full list of features in Microsoft's blog post: https://devblogs.microsoft.com/typescript/announcing-typescript-4-0/

While TypeScript 4 doesn't have any substantial breaking changes (only a few edge cases are affected), expect to see some TypeScript errors in your project as TS 4's more robust checks may catch errors that were ignored before.

# Tcomb Form Deprecations

The Flagship team is preparing to remove `tcomb-form-native` and form components built with it in Flagship 11. `tcomb-form-native` is a complex, poorly-documented library and Flagship's `Form` wrapper adds an additional layer of complexity.

Going forward, forms within Flagship will be written with [Formik](https://formik.org), a form library built from the ground up for React and React Native. The team is working on providing Formik versions of many of the existing forms.

**The following components have been marked deprecated in Flagship 10 and will be removed in Flagship 11:**
* Form
* AddressForm
* CMSFeedback
* ChangePasswordComponent
* CreditCardForm
* EmailForm
* StatefulTextbox
* LoginForm
* PromoForm
* RegistrationForm
* SingleLineForm
* UpdateNameOrEmail

# Fastlane Updates

https://github.com/brandingbrand/flagship/pull/1288

This removes the apiToken env config that could be used to configure App Center uploads. This was previously deprecated in favor of passing in an environment variable instead: APPCENTER_API_TOKEN.

This also removes the :beta lanes from the Fastfiles, as these attempted to upload builds to Hockeyapp which has been shut down. The available lanes are :appcenter and :build for iOS and :appcenter, :appcenter_bundle, and :build for Android.

# SSL Certificate Pinning

Flagship 10 upgrades FSNetwork to support SSL Certificate Pinning. For setup and usage instructions, please refer to our wiki page on the subject: https://github.com/brandingbrand/flagship/wiki/SSL-Pinning-with-FSNetwork