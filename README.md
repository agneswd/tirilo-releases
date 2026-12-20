<p align="center">
  <img src=".github/readme/tirilo.png" width="88" alt="Tirilo logo">
</p>
<h1 align="center">Tirilo</h1>
<p align="center">Chat with your AI bots, review their work and run routines from Windows, Linux or Android.</p>
<p align="center">
  <a href="https://github.com/agneswd/tirilo-releases/releases/latest"><strong>Download Tirilo</strong></a> ·
  <a href="#choose-your-download">Choose a file</a> ·
  <a href="#connect-to-your-server">Pair a device</a> ·
  <a href="https://github.com/agneswd/tirilo-releases/releases">Release notes</a>
</p>

<img width="100%" src=".github/readme/chat-visual.png" alt="Tirilo chat showing release checks for Android and Linux, with two checks left to run on a phone.">

## Choose your download

Open the [latest release](https://github.com/agneswd/tirilo-releases/releases/latest) and expand **Assets**. This repository distributes the client apps. You need access to a Tirilo server to connect your bots.

| Device | Choose the file ending in | Installation |
| --- | --- | --- |
| Windows x64 | `Setup.exe` | Run the installer. |
| Windows x64, portable | `Portable.zip` | Extract the whole archive and run `Tirilo.exe`. |
| Linux x86-64 | `.AppImage` | Allow the file to run as a program, then open it. |
| Most Android phones and tablets | `arm64-v8a.apk` | Open the APK on the device. |
| Android x86-64 | `x86_64.apk` | Use this build for an x86-64 device or emulator. |

Some downloads still use the `guildr` filename prefix. If you see two APKs for your architecture, choose the one starting with `tirilo`. You only need one.

## Connect to your server

1. Get a pairing link or QR code from your server administrator.
2. Open Tirilo on the device you want to add. Paste the link or scan the code.
3. Choose a bot and send a message. Open a task in the conversation to see what the bot did.

Keep pairing links private. Get a fresh code for each device.

## Follow work from your phone

Open a conversation to review a proposed command, answer an approval request or steer a running task. The server keeps running scheduled tasks when you close the app.

<details>
<summary>Preview an approval on a phone</summary>
<p align="center">
  <img src=".github/readme/narrow-chat.png" width="360" alt="Phone layout with a proposed test command, Allow and Deny buttons and queued messages.">
</p>
</details>

### See the week ahead

Use the calendar to check when each bot runs next and which routines need attention.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/schedule.png">
  <img width="100%" src=".github/readme/schedule-light.png" alt="Weekly schedule for backups, inbox checks and pull request reviews.">
</picture>

## Updates and checksums

The desktop app verifies the signature on its update feed. For manual downloads, compare the SHA-256 hash of your file with its entry in `SHA256SUMS` from the same release.

You can ignore the `.nupkg`, `.json` and `.sig` files. The updater uses them. GitHub packages the contents of this downloads repository in the automatic source archives.
