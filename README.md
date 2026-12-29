# Vellivex Messenger for Android and GrapheneOS

**[Download Alpha 78 for Android and GrapheneOS](https://github.com/VellivexSecure/android-downloads/releases/download/messenger-v0.1.0-alpha78/Vellivex-Messenger-0.1.0-alpha78-universal.apk)**

Signed test APK for Android 8 or later on ARM64 and x86-64. Use a test account and fictional messages.

[Installation and update guide](https://www.vellivex.com/blog/messenger-alpha78-android-download) · [Release details](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha78) · [Alpha 77](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha77) · [Alpha 76](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha76) · [Alpha 75](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha75) · [Alpha 74](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha74) · [Alpha 73](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha73) · [Alpha 72](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha72) · [Alpha 71](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha71) · [Alpha 70](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha70) · [Alpha 69](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha69) · [Alpha 68](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha68) · [Alpha 67](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha67) · [Alpha 66](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha66) · [Earlier test builds](https://github.com/VellivexSecure/messenger-android/releases)

## Updating Messenger

Back up chats, My Day and editable Business and Money records before updating. Keep recovery codes separate from the backup files. Open the APK over your existing app and choose **Update**. Stop if Android asks you to uninstall Messenger or clear its data.

The update checker in Alphas 66 to 77 uses this release channel. We tested the signed upgrade from Alpha 77 on an Android 15 emulator. For an earlier test build or a missing update offer, use the manual download above.

## What to try

- In Linked devices, set up a second test ID. Save edits before switching. Reopen Messenger and check each ID’s drafts and alert settings separately.
- Try a chat correction, move a booking and review each affected calendar entry, repeat date, task or reminder before approving changes.
- In a private group, check acknowledgements for guest deadlines. On the host phone, check that sending pauses while a reply is missing.
- Try a Team game and compare each turn before you accept or dispute the result.
- Test your journey notification. Ask a trusted contact to accept a practice invitation in their own direct chat.

Use fictional details and update every participating phone. The host needs a connection to remove guests. Older or offline phones may retain the previous group. Journey alerts never contact help automatically.

Two saved IDs share the app lock and Android permissions. Only the selected ID runs. The other ID’s reminders, messages and guest removal may be delayed. A daily backup or periodic alert can skip a cycle. Check your schedule when you switch back. Switching is unavailable with Emergency PIN, Maximum protection, travel mode, an active call or a running protection VPN. Keep separate Android profiles for independent device permissions.

## Test coverage

The [first build](https://github.com/VellivexSecure/android-downloads/actions/runs/52557876380) and [second build](https://github.com/VellivexSecure/android-downloads/actions/runs/52557986203) produced identical unsigned APKs. The release checks covered 1,431 Messenger unit tests and six keyboard tests. Android emulator checks covered [Android 13](https://github.com/VellivexSecure/android-downloads/actions/runs/52557722175), [Android 14 and a synthetic restore](https://github.com/VellivexSecure/android-downloads/actions/runs/52557876380) and [Android 15](https://github.com/VellivexSecure/android-downloads/actions/runs/52557578620). The [publisher](https://github.com/VellivexSecure/android-downloads/actions/runs/52562885967) checked the signed installer, upgrade and fresh install.

Physical Android and GrapheneOS phones, real speech services, live multi-phone use, TalkBack, all-day battery measurements, independent key witnessing and an external security audit remain outstanding.

## Check the installer

- Package `com.vellivex.messenger.alpha`
- Version `0.1.0-alpha78` (78)
- Size 157,344,188 bytes
- SHA-256 `700fff6507808f8a2689fdcccf7245b41338c6470008650706a11a3dc2dae8ad`
- Signing certificate SHA-256 `3aac05cadcd0cb90dff2474118586d537ce45cf177f237aa90a84a6ed3400df2`

## Source and licences

[Alpha 78 source ZIP](https://github.com/VellivexSecure/android-downloads/releases/download/source-v0.1.0-alpha78/V-Security-Source.zip) · [GNU GPL v3 or later](https://spdx.org/licenses/GPL-3.0-or-later.html) · [VGuard list and credits](vguard/README.md)

The corresponding source archive includes the Matrix SDK changes and licence notices. Use the universal APK to install Messenger.

Source ZIP SHA-256 `3ae61133eef333ade09230a9901f253aac19eb77633db1d3bfa1728fd45f40b9`

For help, contact [Vellivex](mailto:v@vellivex.com).
