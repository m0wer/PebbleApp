# Pebble mobile app custom build

This repository tracks the [official Pebble mobile app](https://github.com/coredevices/mobileapp)
and carries a small patch stack for personal builds. Refer to the upstream repository for the full
architecture, development, and contribution documentation.

**[Download the latest Android release](https://github.com/m0wer/PebbleApp/releases/latest)**

## Changes

- Preserve and export detailed health and sleep-classification context
  ([upstream issue #347](https://github.com/coredevices/mobileapp/issues/347)).
- Retain, analyze, and export watch battery history
  ([upstream issue #320](https://github.com/coredevices/mobileapp/issues/320)).
- Expose the firmware's double-flick notification setting (`publish/double-flick-settings`).
- Stream raw watch voice recordings to PebbleKit JS (`publish/raw-voice-pkjs`; requires the
  [firmware API from PR #1035](https://github.com/coredevices/PebbleOS/pull/1035)).
- Add OpenAI-compatible voice transcription
  ([upstream PR #261](https://github.com/coredevices/mobileapp/pull/261)).
- Sort Rebble app-store collections by likes (`publish/appstore-likes-sort`).
- Persist and export firmware sleep diagnostics (`publish/sleep-diagnostics`).
- Back up and restore third-party watch app data with watch authorization (requires compatible
  PebbleOS firmware).
- Check compatible Core watch firmware from [m0wer/PebbleOS](https://github.com/m0wer/PebbleOS).

Branches named `publish/*` contain focused changes based directly on the upstream branch.

## Install

Download `PebbleApp-*.apk` from the
[latest release](https://github.com/m0wer/PebbleApp/releases/latest). On the Android device, allow
the browser or file manager to install unknown apps, then open the APK and approve the installation.
You can also install it over ADB:

```shell
adb install -r PebbleApp-*.apk
```

The release has a stable fork signature that differs from the official app. If Android reports a
signature mismatch, uninstall the existing `coredevices.coreapp` package first; uninstalling
removes its local app data. Future releases from this fork can then be installed as updates.

For a stable signed release, add `ANDROID_RELEASE_KEYSTORE` (the base64-encoded JKS),
`RELEASE_KEYSTORE_PASSWORD`, `RELEASE_KEYSTORE_ALIAS`, and `RELEASE_KEY_PASSWORD` as repository
secrets, then push a three- or four-component numeric tag such as `1.10.0.3`. The release workflow
builds the signed APK, creates the GitHub Release, and attaches the APK and its SHA-256 checksum.

The regular **Build** workflow provides an `android-debug-apk` for development and an
`android-installable-apk` signed like tagged releases. Use the installable artifact to update an
existing release without uninstalling it or losing app data.

Compatible stable PebbleOS releases are checked automatically for Core watches. Enable **Use GitHub
CI firmware** in the app's Debug settings to check the latest CI prerelease instead.
Update checks recognize installed firmware by its commit, including builds published under a
different release label, and compare firmware commit times instead of release publication times.

### Upgrading to 1.15.0.2

Install over the previous fork APK without uninstalling. Database upgrades preserve health,
battery history, watch settings, and upstream permission decisions.

App-data backup now requires PebbleOS `v4.41.0-m0wer.1` or newer. Older firmware remains usable,
but backup is unavailable. Optional sunrise/sunset pin-kind attributes are omitted unless the
watch advertises both the upstream timeline capability and the new fork backup capability;
this also limits those optional attributes on upstream firmware.

### Fork firmware based on PebbleOS 4.48.3

Update the app before the watch. This firmware sends a new battery report layout, which older app
versions discard. Battery reports from earlier fork firmware are still read.

To build locally, copy `androidApp/src/google-services-dummy.json` to
`androidApp/src/google-services.json`, then run `./gradlew :androidApp:assembleDebug`. iOS builds
require macOS, Xcode, CocoaPods, and a physical device for watch connectivity.

## License

The combined mobile app remains available under [GNU GPLv3](LICENSE) or Core Devices'
[commercial terms](LICENSE-COMMERCIAL), as applicable. Original patches authored by m0wer are also
offered under the [MIT License](LICENSE-MIT) to the extent that m0wer owns them. The MIT grant does
not relicense upstream or third-party code, and distribution of the combined app must comply with
its applicable license.
