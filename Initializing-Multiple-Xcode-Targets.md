Flagship 10 adds support for having multiple targets in a project's workspace. This is exposed with the `extensions` property added to environments:

```
  /**
   * Add target extensions when initing.
   * Requires additional provisioning profiles to be generated.
   * Useful for Rich Push notifications or widgets.
   */
  extensions?: IOSExtension[];
```

The definition of an extension is as follows:

```
interface IOSExtension {
  /**
   * Provisioning profile of the target extension
   * ex: Flagship Project Extension
   */
  provisioningProfileName: string;
  /**
   * Bundle id for target extension
   * ex: com.company.project.extension
   */
  bundleExtensionId: string;
  /**
   * Path from project root source
   */
  extensionPath: string;
  /**
   * Display name of target extension
   */
  displayName?: string;
  /**
   * PList file name in extension folder
   * Extension-Info.plist
   */
  plistName?: string;
  /**
   * Entitlements file name in extension folder
   */
  entitlements: string;
  /**
   * Additional occurrences where text needs to be replaced on init
   * Ex: Set a PList attribute
   */
  additionalFiles?: FindReplaceFile[];
  /**
   * Path to frameworks that need to be copied into target
   * Needed for Widgets of apps using frameworks
   */
  frameworks?: string[];
}

interface FindReplaceFile {
  oldText: string;
  newText: string;
  /**
   * Path to files relative to ios root
   */
  paths: string[];
}
```