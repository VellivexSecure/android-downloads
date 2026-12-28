# Vellivex Messenger for Android and GrapheneOS

**[Download Alpha 71 for Android and GrapheneOS](https://github.com/VellivexSecure/android-downloads/releases/download/messenger-v0.1.0-alpha71/Vellivex-Messenger-0.1.0-alpha71-universal.apk)**

Signed test APK for Android 8 or later on ARM64 and x86-64. Use a test account and fictional messages.

[Installation and update guide](https://www.vellivex.com/blog/messenger-alpha71-android-download) · [Release details](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha71) · [Alpha 70](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha70) · [Alpha 69](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha69) · [Alpha 68](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha68) · [Alpha 67](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha67) · [Alpha 66](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha66) · [Earlier test builds](https://github.com/VellivexSecure/messenger-android/releases)

## Updating Messenger

Back up your chats and Life entries before updating. Keep your recovery details separate from both backups. Open the APK over your existing app and choose **Update**. Stop if Android asks you to uninstall Messenger or clear its data.

The update check can find Alpha 71 from Alpha 61, 65, 66, 67, 68, 69 and 70. Use the manual download on Alpha 59 or 60.

## What to try

Open **Life** for your timeline, household plans or work and bills. Use **Find time** before moving a plan. If two people edit a shopping list, review conflicts before posting the combined list. In groups, try **Catch up**, open a thread or play Lantern Bay together.

The Business job board links related documents. The 90-day Money estimate shows where your balance could fall short. Check your entries before relying on an estimate.

If key histories disagree, Messenger pauses sending and calls, including after reopening the app. Compare signed records with someone you trust through another channel. If a scheduled message is held, check the chat before trying again.

Life exports leave out Money, Business and reminders unless you choose them. Skipped dates in a repeating plan stay on the original device. Keep that phone until you have checked what transferred.

## Test coverage

The [Android 14 checks](https://github.com/VellivexSecure/android-downloads/actions/runs/52256024370) covered reopening a saved security hold and isolating encrypted records by session. [All 110 Android 15 emulator checks](https://github.com/VellivexSecure/android-downloads/actions/runs/52256158994) passed, covering storage, identity, alerts, media, planning, groups and games.

The [Android 15 update test](https://github.com/VellivexSecure/android-downloads/actions/runs/52278476094) installed Alpha 70, updated it to the signed Alpha 71 and reopened it with a network delay, offline and after reconnection. The emulator had no signed-in account or stored chat history.

Call checks used simulated audio, video and network interruptions. Testing on physical Android and GrapheneOS phones, including live calls, real chat histories, background alerts and battery use, remains open. The security review was internal. An external audit and independent key-history witness are outstanding.

## Check the installer

- Package `com.vellivex.messenger.alpha`
- Version `0.1.0-alpha71` (71)
- Size 156,373,378 bytes
- SHA-256 `a097f45f24a51823c5c184d096db50d2f45d2b6098b88daec764822a204b655e`
- Signing certificate SHA-256 `3aac05cadcd0cb90dff2474118586d537ce45cf177f237aa90a84a6ed3400df2`

## Source and licences

[Alpha 71 source ZIP](https://github.com/VellivexSecure/android-downloads/releases/download/source-v0.1.0-alpha71/V-Security-Source.zip) · [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html) · [VGuard list and credits](vguard/README.md)

The corresponding source archive includes the Matrix SDK changes and licence notices. Use the universal APK to install Messenger.

Source ZIP SHA-256 `cfd89ad3e7224692f072ebc43ffdbd64ec9d7b94d4fcd6a5ad9b4157c0adb055`

For help, contact [Vellivex](mailto:v@vellivex.com).
