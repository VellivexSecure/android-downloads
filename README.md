# Vellivex Messenger for Android and GrapheneOS

**[Download Alpha 77 for Android and GrapheneOS](https://github.com/VellivexSecure/android-downloads/releases/download/messenger-v0.1.0-alpha77/Vellivex-Messenger-0.1.0-alpha77-universal.apk)**

Signed test APK for Android 8 or later on ARM64 and x86-64. Use a test account and fictional messages.

[Installation and update guide](https://www.vellivex.com/blog/messenger-alpha77-android-download) · [Release details](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha77) · [Alpha 76](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha76) · [Alpha 75](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha75) · [Alpha 74](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha74) · [Alpha 73](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha73) · [Alpha 72](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha72) · [Alpha 71](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha71) · [Alpha 70](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha70) · [Alpha 69](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha69) · [Alpha 68](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha68) · [Alpha 67](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha67) · [Alpha 66](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha66) · [Earlier test builds](https://github.com/VellivexSecure/messenger-android/releases)

## Updating Messenger

Back up chats, My Day and editable Business and Money records before updating. Keep recovery codes separate from the backup files. Open the APK over your existing app and choose **Update**. Stop if Android asks you to uninstall Messenger or clear its data.

The update checker in Alphas 66 to 76 uses this release channel. We tested the signed upgrade from Alpha 76 on an Android 15 emulator. For an earlier test build or a missing update offer, use the manual download above.

## What to try

- Move one recurring appointment, check a proposed time against a followed rota and compare quantities in a shared shopping list.
- In a private group, set two guest deadlines. Check for acknowledgements before relying on a pause. Keep the host phone online to remove a guest.
- In a verified direct chat, try an eligible untimed file. Choose to save an encrypted pause for up to 15 minutes, then reopen the file on the same phone.
- Pin a VGuard warning and scan again after a settings change. Check for a confirmed result.
- Start a Headline round with friends. After submissions close, vote or abstain. Check that you agree on the result.

Use the same build on all participating phones. Older or offline apps can retain a previous member list. The host must review other guest timers after a membership change. Separate work and personal sign-ins require separate Android profiles. A safety check-in can prepare a follow-up for review. It does not call for help.

## Test coverage

The [first build](https://github.com/VellivexSecure/android-downloads/actions/runs/52539356942) and [second build](https://github.com/VellivexSecure/android-downloads/actions/runs/52539533663) produced identical unsigned APKs. The release checks covered 1,388 Messenger unit tests and six keyboard tests. Android emulator checks covered [Android 13](https://github.com/VellivexSecure/android-downloads/actions/runs/52541842699), [Android 14 and a synthetic restore](https://github.com/VellivexSecure/android-downloads/actions/runs/52539356942) and [Android 15](https://github.com/VellivexSecure/android-downloads/actions/runs/52541971499). The [publisher](https://github.com/VellivexSecure/android-downloads/actions/runs/52546613560) checked the signed installer, upgrade and fresh install.

Physical Android and GrapheneOS phones, real speech services, live multi-phone use, TalkBack, all-day battery measurements, independent key witnessing and an external security audit remain outstanding.

## Check the installer

- Package `com.vellivex.messenger.alpha`
- Version `0.1.0-alpha77` (77)
- Size 157,213,116 bytes
- SHA-256 `f3337f8ec9abe12b0bfed11b4eec2bced43d3d5d98c9468ad7cd26e9b00edebe`
- Signing certificate SHA-256 `3aac05cadcd0cb90dff2474118586d537ce45cf177f237aa90a84a6ed3400df2`

## Source and licences

[Alpha 77 source ZIP](https://github.com/VellivexSecure/android-downloads/releases/download/source-v0.1.0-alpha77/V-Security-Source.zip) · [GNU GPL v3 or later](https://spdx.org/licenses/GPL-3.0-or-later.html) · [VGuard list and credits](vguard/README.md)

The corresponding source archive includes the Matrix SDK changes and licence notices. Use the universal APK to install Messenger.

Source ZIP SHA-256 `c3e8c511e202c48fa0b96306578bdfff0cb56ceae4d5ff930b041151f80db4a4`

For help, contact [Vellivex](mailto:v@vellivex.com).
