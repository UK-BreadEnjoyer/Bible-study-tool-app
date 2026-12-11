# Bible Study Tool app

APK releases and the in-app update manifest (`version.json`) for the Bible Study Tool Android app (`com.cameron.studytool`).

The app checks `version.json` on open. If a newer `versionCode` is available, it downloads the APK from the matching GitHub Release, verifies its SHA-256 against the manifest, and opens the system installer. Updates keep the same package name and signing key, so local data is preserved.

## Publishing a new release

1. Build and sign the APK with a higher `versionCode`.
2. Create a GitHub Release tagged `v<versionName>` (for example `v1.0.2`) and upload the APK named `study-tool-<versionName>.apk`.
3. Update `version.json` with the new versionCode, versionName, downloadUrl, sha256 and sizeBytes.
