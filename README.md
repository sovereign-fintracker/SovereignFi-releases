<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="SovereignFi. Own your money. Private, local-first personal finance." src="assets/hero-light.svg" width="960">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/chips-dark.svg">
  <img alt="Platforms: Android, Wear OS, iPhone, Mac, Web and Windows" src="assets/chips-light.svg" height="40">
</picture>

</div>

## What is SovereignFi?

SovereignFi is a personal finance app that keeps your money data on your own device. Track accounts, cards, budgets, goals, subscriptions, trips and shared group expenses in one place. Gmail statements are read on your phone and are never sent to an AI service or a server. Cloud sync is optional and part of Pro. It is an early beta, so expect rough edges while we fix them.

## Get it

<div align="center">
<a href="https://github.com/sovereign-fintracker/SovereignFi-releases/releases/latest">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/get-app-dark.svg">
  <img alt="Get the app. Download the latest Android APK from GitHub Releases." src="assets/get-app-light.svg" width="960">
</picture>
</a>
</div>

Every release lists its files under **Assets**. The newest build is always at the top of [Releases](https://github.com/sovereign-fintracker/SovereignFi-releases/releases).

<details open>
<summary><b>Android</b> (Android 7.0 or newer)</summary>

1. Open [the latest release](https://github.com/sovereign-fintracker/SovereignFi-releases/releases/latest) on your phone and download the `SovereignFi-beta-<version>-<code>.apk` file.
2. Open the file. If Android asks, allow your browser or file manager to **Install unknown apps**.
3. Tap **Install**.
4. Later, the app tells you when a newer version is published: tap **Update** in the **Update available** sheet, then **Install**. Updates install over the current app and keep your data.

</details>

<details>
<summary><b>Wear OS</b></summary>

The watch app is not attached to a release yet, so it is not a one-tap install. When a watch APK is published, the steps are:

1. Pair the watch with your phone using the watch maker's app and keep Bluetooth on.
2. On the watch, tap **Build number** 7 times (Settings, About, Software), then turn on **ADB debugging** and **Wireless debugging** in Developer options. Keep the watch and your computer on the same Wi-Fi.
3. On your computer: `adb pair <watch-ip>:<pairing-port>` (enter the code the watch shows), then `adb connect <watch-ip>:<port>`.
4. Install the APK: `adb -s <watch-ip>:<port> install -r <watch-apk>.apk`.

The watch app and the phone app must be signed with the same key to pair.

</details>

<details>
<summary><b>iPhone and Mac</b></summary>

**iPhone** (iOS 27 or newer). The build is unsigned, so you sign it yourself with your own Apple ID. No paid developer account is needed.

1. Install [AltStore](https://altstore.io) or [Sideloadly](https://sideloadly.io) on your computer.
2. Download the `.ipa` from the [iOS release](https://github.com/sovereign-fintracker/SovereignFi-releases/releases?q=ios&expanded=true).
3. Open it in AltStore or Sideloadly and sign in with your Apple ID.
4. On the iPhone, trust the profile in **Settings, General, VPN and Device Management**. A free Apple ID signs apps for 7 days, so re-sign before it expires.

**Mac** (macOS 26 or newer). Download the `.dmg` from the [macOS release](https://github.com/sovereign-fintracker/SovereignFi-releases/releases?q=macos&expanded=true), drag **SovereignFi** to **Applications**, then right-click it and choose **Open** the first time. The app is not notarized yet. Google sign-in is not available in the Mac build yet; sign in with email.

</details>

<details>
<summary><b>Web and Windows</b></summary>

Web and Windows clients are in development and are not published as downloads yet. For news, the privacy policy and the terms, see the [SovereignFi website](https://project-61c019b5-240a-447f-bcd.web.app).

</details>

## Features

<table>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-dashboard-dark.svg"><img alt="Dashboard and widgets" src="assets/card-dashboard-light.svg" width="460"></picture></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-budgets-dark.svg"><img alt="Budgets with spending pace" src="assets/card-budgets-light.svg" width="460"></picture></td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-accounts-dark.svg"><img alt="Accounts and real card visuals" src="assets/card-accounts-light.svg" width="460"></picture></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-goals-dark.svg"><img alt="Goals" src="assets/card-goals-light.svg" width="460"></picture></td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-groups-dark.svg"><img alt="Groups and Trips" src="assets/card-groups-light.svg" width="460"></picture></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-insights-dark.svg"><img alt="Smart insights and forecast" src="assets/card-insights-light.svg" width="460"></picture></td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-backup-dark.svg"><img alt="Backup: Drive, Telegram, Phone" src="assets/card-backup-light.svg" width="460"></picture></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-privacy-dark.svg"><img alt="Privacy: on-device processing" src="assets/card-privacy-light.svg" width="460"></picture></td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-wear-dark.svg"><img alt="Wear OS companion" src="assets/card-wear-light.svg" width="460"></picture></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-desktop-dark.svg"><img alt="Web and Windows clients" src="assets/card-desktop-light.svg" width="460"></picture></td>
</tr>
</table>

## Screenshots

<!--
Screenshots are not added yet. When they are, put the image files in assets/ and list them here with alt text, width 240.
-->

Screenshots are coming soon.

## Privacy and security

- **On-device processing.** Gmail statements are read on your device and are never sent to any AI service or server.
- **Encrypted backups.** Backups to a phone folder, Google Drive or Telegram are encrypted with a backup password you choose. Without the password there is no backup.
- **Sensitive fields.** Backup logs and the History page hide secrets such as passwords, PINs, CVVs and card numbers.
- **You are in control.** Cloud sync is optional (Pro). Free accounts keep everything on the device.

Read the full [Privacy Policy](https://project-61c019b5-240a-447f-bcd.firebaseapp.com/privacy) and [Terms of Service](https://project-61c019b5-240a-447f-bcd.firebaseapp.com/terms).

## What's new in beta-1.0.6

beta-1.0.6 is the next release and is not published yet. This is what is in it so far:

- **Accounts page:** Credit Health is now a page in the summary pager, the Accounts chart is the same donut as the History page, and tabs can be customised in Personalization (icons, labels, scrollable or fixed).
- **Real card visuals:** card accounts show realistic card artwork (22 issuer styles) above the list.
- **Add Account sheet:** redesigned with a live card preview, and you can scan a card to fill it in (the CVV is never scanned).
- **Fixes:** the AI chat message box is no longer hidden by the keyboard, the account avatar on the Add Transaction sheet is centred, and bank SMS and notification detection works again.
- **Wear OS:** Budgets and Bills glances and an optional account chooser.

Details for earlier versions are on each [release page](https://github.com/sovereign-fintracker/SovereignFi-releases/releases).

## What's next

Ideas on the way: say-it voice and text actions, a server-checked Pro entitlement, better large-screen layouts and a Linux client study. Nothing here has a date.

## Requirements

| Platform | Minimum | Format | Signing |
| --- | --- | --- | --- |
| Android | Android 7.0 | `.apk` | Signed |
| iPhone | iOS 27 | `.ipa` | Unsigned, sign with your Apple ID |
| Mac | macOS 26 | `.dmg` | Ad-hoc, not notarized |

## Support

Questions, bugs or feedback: [support@sovereignfi.com](mailto:support@sovereignfi.com).

<div align="center">
<sub>SovereignFi. Own your money.</sub>
</div>
