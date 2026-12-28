# Vellivex Messenger for Android and GrapheneOS

**[Download Alpha 73 for Android and GrapheneOS](https://github.com/VellivexSecure/android-downloads/releases/download/messenger-v0.1.0-alpha73/Vellivex-Messenger-0.1.0-alpha73-universal.apk)**

Signed test APK for Android 8 or later on ARM64 and x86-64. Use a test account and fictional messages.

[Installation and update guide](https://www.vellivex.com/blog/messenger-alpha73-android-download) · [Release details](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha73) · [Alpha 72](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha72) · [Alpha 71](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha71) · [Alpha 70](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha70) · [Alpha 69](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha69) · [Alpha 68](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha68) · [Alpha 67](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha67) · [Alpha 66](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha66) · [Earlier test builds](https://github.com/VellivexSecure/messenger-android/releases)

## Updating Messenger

Back up your chats and Life entries before updating. Keep your recovery details separate from both backups. Open the APK over your existing app and choose **Update**. Stop if Android asks you to uninstall Messenger or clear its data.

The update check can find Alpha 73 from Alpha 61, 65, 66, 67, 68, 69, 70, 71 and 72. Use the manual download on Alpha 59 or 60.

## What to try

In **Life**, give bookings and meals a length and review overlaps, even across midnight. Check the day ahead, plan when to leave and review shopping list changes before sharing them.

In **Business**, link a customer to a booking, check staff and equipment together and review part-payments. In **Money**, add up receipt lines and compare them with the original. These records are local. Use fictional examples.

Compare linked devices when the inbox is open. This can flag a new ID but cannot block a sign-in. Try a short voice draft on a compatible Android 12 or later device. Review it before sending. A group room invitation lasts up to an hour and is open to the whole group. For a smaller audience, start a separate group. Try a knockout tournament for two, four or eight players.

**Moving phones** takes separate copies for chats, planner data and editable Business and Money records. Select the Alpha 73 planner option for appointment and meal lengths. For the separate editable file, both sections must be visible and the destination must have empty records and unused numbering. Check each restore before giving up the original phone. Private time capsules stay behind. Check alarms after restoring.

## Test coverage

The [build and Android 14 checks](https://github.com/VellivexSecure/android-downloads/actions/runs/52311341598) covered 1,227 Messenger unit tests, six keyboard tests and saved state on an emulator. [Android 13](https://github.com/VellivexSecure/android-downloads/actions/runs/52311938191) exercised 36 offline tests and [Android 15](https://github.com/VellivexSecure/android-downloads/actions/runs/52311572182) ran another 144. The [Android publisher](https://github.com/VellivexSecure/android-downloads/actions/runs/52338893374) verified the signature, source, downloads and an in-place update from Alpha 72.

The security review was internal. Testing on physical Android and GrapheneOS devices, real network changes and full two-phone transfers remains open. An external audit and an independent witness for key history are also outstanding.

## Check the installer

- Package `com.vellivex.messenger.alpha`
- Version `0.1.0-alpha73` (73)
- Size 156,602,754 bytes
- SHA-256 `69442819e4608af6c373b2775776def4aee53d0cf2f4f6bff0236f40c778ce0d`
- Signing certificate SHA-256 `3aac05cadcd0cb90dff2474118586d537ce45cf177f237aa90a84a6ed3400df2`

## Source and licences

[Alpha 73 source ZIP](https://github.com/VellivexSecure/android-downloads/releases/download/source-v0.1.0-alpha73/V-Security-Source.zip) · [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html) · [VGuard list and credits](vguard/README.md)

The corresponding source archive includes the Matrix SDK changes and licence notices. Use the universal APK to install Messenger.

Source ZIP SHA-256 `ee1a6ca3b844d4737bd6859a4c659ffcdeaa73a28d6965761d53bbfebe446eaa`

For help, contact [Vellivex](mailto:v@vellivex.com).
