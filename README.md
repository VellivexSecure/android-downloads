# Vellivex Messenger for Android and GrapheneOS

**[Download Alpha 76 for Android and GrapheneOS](https://github.com/VellivexSecure/android-downloads/releases/download/messenger-v0.1.0-alpha76/Vellivex-Messenger-0.1.0-alpha76-universal.apk)**

Signed test APK for Android 8 or later on ARM64 and x86-64. Use a test account and fictional messages.

[Installation and update guide](https://www.vellivex.com/blog/messenger-alpha76-android-download) · [Release details](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha76) · [Alpha 75](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha75) · [Alpha 74](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha74) · [Alpha 73](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha73) · [Alpha 72](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha72) · [Alpha 71](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha71) · [Alpha 70](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha70) · [Alpha 69](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha69) · [Alpha 68](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha68) · [Alpha 67](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha67) · [Alpha 66](https://github.com/VellivexSecure/android-downloads/releases/tag/messenger-v0.1.0-alpha66) · [Earlier test builds](https://github.com/VellivexSecure/messenger-android/releases)

## Updating Messenger

Back up chats, My Day and editable Business and Money records before updating. Keep recovery codes separate from the backup files. Open the APK over your existing app and choose **Update**. Stop if Android asks you to uninstall Messenger or clear its data.

The update checker in Alphas 66 to 75 uses this release channel. We tested the signed upgrade from Alpha 75 on an Android 15 emulator. For an earlier test build or a missing update offer, use the manual download above.

## What to try

- In My Day, link a one-off appointment to a local calendar. The event is called **Reserved**. Android asks for calendar read and write access. Review incoming time changes before accepting. Stopping the link leaves the phone event in place.
- In a verified chat, follow your own new photos in one album. Keep the chat open and unlocked on unmetered Wi-Fi. The session can keep small encrypted previews for an hour, up to eight photos or 12 MiB of source data. Keep your originals.
- Try **Allow once** or **Decline** for captions in a direct call between two Alpha 76 phones. You can withdraw permission during the call.

Compare signed device keys on two trusted phones. In **Life**, review dates suggested from a chat, move linked steps around existing bookings and prepare calendar entries titled Reserved. VGuard brings unchecked warnings forward.

Try comparing files, pausing an eligible download or reviewing selected photos for Memories. Work through restores one section at a time. In a shared plan, check offered shifts for clashes or repeat a rota. Compare team scores in chat. The statement check uses pasted records and has no connection to a bank.

Guest removal needs the organiser’s phone and can be delayed. Confirm removal yourself. Experimental captions need both people’s agreement and a trusted on-device English speech service on Android 13 or later. Some services may use the microphone instead. Use fictional speech only.

## Test coverage

The [build and Android 14 checks](https://github.com/VellivexSecure/android-downloads/actions/runs/52522188980) covered 1,352 Messenger unit tests and six keyboard tests. We compared a [separate build](https://github.com/VellivexSecure/android-downloads/actions/runs/52522583757), exercised privacy and app features on [Android 13](https://github.com/VellivexSecure/android-downloads/actions/runs/52522466843) and [Android 15](https://github.com/VellivexSecure/android-downloads/actions/runs/52524048919) and checked the [signed update and public files](https://github.com/VellivexSecure/android-downloads/actions/runs/52527448700).

An additional local Android 15 software emulator needed longer startup time. The accelerated Android 15 tests used standard timing. The security review was internal. Testing on physical Android and GrapheneOS devices, real mobile networks, speech recognition and two-phone transfers remains open. No independent key witness or external audit has been completed.

## Check the installer

- Package `com.vellivex.messenger.alpha`
- Version `0.1.0-alpha76` (76)
- Size 157,000,124 bytes
- SHA-256 `0b0c328d625cfa50d705e7b77f7b72e6377526d7f63cbdf5e413d90ea3b01e81`
- Signing certificate SHA-256 `3aac05cadcd0cb90dff2474118586d537ce45cf177f237aa90a84a6ed3400df2`

## Source and licences

[Alpha 76 source ZIP](https://github.com/VellivexSecure/android-downloads/releases/download/source-v0.1.0-alpha76/V-Security-Source.zip) · [GNU GPL v3 or later](https://spdx.org/licenses/GPL-3.0-or-later.html) · [VGuard list and credits](vguard/README.md)

The corresponding source archive includes the Matrix SDK changes and licence notices. Use the universal APK to install Messenger.

Source ZIP SHA-256 `12206c4efa0e8e4f8ab9a025292eb122b52dab084e28f6ae5a902a774b2cd827`

For help, contact [Vellivex](mailto:v@vellivex.com).
