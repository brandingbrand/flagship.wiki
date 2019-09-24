You'll need to sign your apps in order to publish to an app store or a distribution service such as Hockeyapp. Flagship provides scripts to sign your apps so this can be performed locally or on a CI service. Because the Android and iOS native projects are regenerated every time `init` is run, you'll need to re-sign your apps whenever this occurs.

# iOS

## Configuration

First, add the following to your environment configuration:

```js
buildConfig: {
  ios: {
    appleCert: '../path/to/apple.cer',
    distCert: '../path/to/dist.cer',
    distP12: '../path/to/dist.p12',
    profilesDir: '../path/to/profiles',
    provisioningProfileName: 'profile name',
    exportTeamId: 'DEVELOPER_TEAM_ID'
  }
},
```

All paths should be relative to the `env` directory.

**appleCert** is the path to the Apple WWDR Certificate, which can be downloaded from [Apple's website](https://www.apple.com/certificateauthority/).

**distCert** and **distP12** should be paths to the .cer and .p12 files created through the Apple Developer website for your app.

**profilesDir** should be a path to a *directory* (not individual file) containing the Provisioning Profile(s) for your app as created through the Apple Developer website.

**provisioningProfileName** is the name of the provisioning profile to use. This should be the name defined when configured in Apple Developer, not the file name.

**exportTeamId** is the Apple identifier for your organization. It's a 10-character alphanumeric string.

## Script

The script to sign your app is located in `node_modules/@brandingbrand/flagship/dist/add-keys-ios-internal.js` and should be run as follows:

```bash
node node_modules/@brandingbrand/flagship/dist/add-keys-ios-internal.js
```

This script requires one environment variable, `DISTRIBUTION_CERT_PASS`. This should be the password used when the .p12 file was exported from Keychain Access.

# Android

## Configuration

First, add the following to your environment configuration:

```js
buildConfig: {
  android: {
    storeFile: '../path/to/store.keystore',
    keyAlias: 'name of alias'
  }
}
```

**storeFile** should be a path to the .keystore file for your app. This should be relative to the `env` directory.

**keyAlias** should be the alias name that you used when you generated your .keystore file.

For more information regarding the keystore file and alias, refer to React Native's documentation: https://facebook.github.io/react-native/docs/signed-apk-android.

## Script

The script to sign your Android project is located in `node_modules/@brandingbrand/flagship/dist/add-keys-android-internal.js` and should be run as follows:

```bash
node node_modules/@brandingbrand/flagship/dist/add-keys-android-internal.js
```

The script requires two environment variables, `STORE_PASSWORD` and `KEY_PASSWORD`. You will have been prompted to provide these values when you generated your keystore. Again, refer to the aforementioned RN documentation for more information.