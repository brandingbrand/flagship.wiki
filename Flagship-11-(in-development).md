# IMPORTANT: This document describes an in-development release for which neither the code nor documentation should be considered final.

# Dependency Updates

## react-native-webview

If your project includes react-native-webview as a dependency, you should upgrade to the latest version due to a [security vulnerability](https://github.com/advisories/GHSA-36j3-xxf7-4pqg) within v10.

The fix in v11 changes how react-native-webview handles links that are intended to open in new windows/tabs. By default, these will now prompt the user to open said links in their native browser. You can read more about the changes here: https://github.com/react-native-webview/react-native-webview/releases/tag/v11.0.0