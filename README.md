# 3R PRIME — public releases

Public downloads and update information for the **3R PRIME** Android app by 3R Company.

This repository contains only the published APK builds and the update manifest
(`docs/update.json`). The app source code is not published here.

## Update manifest

`docs/update.json` is what the app's built-in updater reads:

```json
{
  "version": "1.0.0",
  "build": 1,
  "apk_url": "https://github.com/.../releases/download/v1.0.0/....apk",
  "notes": "..."
}
```

- `build` is the app's versionCode. The updater offers an update only when `build`
  is greater than the installed build.
- `apk_url` points at the APK asset of the matching release below.

## Downloads

Every APK is attached to a release on the Releases page.
