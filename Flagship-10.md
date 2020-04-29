# NOTE: This document represents a future release and should not be relied upon until this message is removed and the release has been published

https://github.com/brandingbrand/flagship/pull/1288

BREAKING CHANGE: This removes the apiToken env config that could be used to configure App Center uploads. This was previously deprecated in favor of passing in an environment variable instead: APPCENTER_API_TOKEN.

This also removes the :beta lanes from the Fastfiles, as these attempted to upload builds to Hockeyapp which has been shut down. The available lanes are :appcenter and :build for iOS and :appcenter, :appcenter_bundle, and :build for Android.