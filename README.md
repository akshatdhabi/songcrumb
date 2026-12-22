<p align="center">
  <img src="docs/assets/app-icon.svg" width="104" height="104" alt="Songcrumb app icon, a bitten record">
</p>

<h1 align="center">Songcrumb</h1>

<p align="center">
  <strong>Keep the words close.</strong><br>
  Lyrics for whatever’s playing, right under your Mac’s menu bar.
</p>

<p align="center">
  <a href="https://github.com/akshatdhabi/songcrumb/releases/download/v1.1.0/Songcrumb-1.1.0-arm64.dmg"><strong>Download for Mac</strong></a>
  &nbsp; · &nbsp;
  <a href="https://akshatdhabi.github.io/songcrumb/">Website</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/akshatdhabi/songcrumb/releases/download/v1.1.0/Songcrumb-1.1.0-arm64.zip">ZIP</a>
  &nbsp; · &nbsp;
  <a href="docs/SETUP.md">Setup guide</a>
</p>

<p align="center"><sub>macOS 14+ · Apple Silicon (M1 and later) · v1.1 developer preview · MIT</sub></p>

<p align="center">
  <a href="https://akshatdhabi.github.io/songcrumb/"><img src="docs/media/page-tour.gif" width="100%" alt="The Songcrumb website playing itself: a small Mac desktop goes from morning to evening while lyrics scroll beneath the menu bar."></a>
  <br><sub>A tour of the website. The desktop is an illustration, and its song is made up.</sub>
</p>

## What it does

Play a song and Songcrumb finds its lyrics, then keeps three lines in view while you work. The current line glows and the rest fade back.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/media/scene-in-time.png" alt="Illustration: the lyrics panel beneath the menu bar with the current line lit, above a music player.">
      <br><strong>It keeps time with the song</strong><br>
      Synced lyrics scroll on time. Songs without timestamps show plain text, marked as unsynced.
    </td>
    <td width="50%" valign="top">
      <img src="docs/media/scene-players.png" alt="Illustration: the same song playing in Apple Music, with the lyrics panel following it.">
      <br><strong>Play it wherever you like</strong><br>
      Spotify, Apple Music or YouTube Music. Switch players and the words keep up.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/media/scene-on-top.png" alt="Illustration: a to-do list window passing behind the lyrics panel.">
      <br><strong>Your windows go under it</strong><br>
      Attach it beneath the menu bar or float it anywhere. Lock it and clicks pass through to the app below.
    </td>
    <td width="50%" valign="top">
      <img src="docs/media/scene-settings.png" alt="Illustration: a wider lyrics panel with larger, peach-coloured lyrics in the evening.">
      <br><strong>Set it, then forget it</strong><br>
      Choose the typeface, size, highlight colour, opacity and width.
    </td>
  </tr>
</table>

It also works on **any screen**: pick the monitor in Settings or the menu bar, and it holds its place in full-screen apps and clears the camera notch. If the lyrics server hiccups, it **retries in the background** with no alerts.

## Works with

| Player | How it connects |
| :--- | :--- |
| Spotify | Desktop app, via macOS Automation |
| Apple Music | Desktop app, via macOS Automation |
| YouTube Music | Browser companion for Chrome, Edge or Brave (experimental) |

No account, no email, no API key, no analytics. Songcrumb reads the track details and playback position from your player, and sends the song's title, artist, album and duration to the lyrics lookup. It doesn't capture audio or your screen, and it doesn't save lyrics or listening history to disk.

## Install

1. **[Download the DMG](https://github.com/akshatdhabi/songcrumb/releases/download/v1.1.0/Songcrumb-1.1.0-arm64.dmg)** and drag Songcrumb into Applications.
2. **Open it.** The quotation-mark icon appears in your menu bar. Click **Preview overlay** to see it working before you connect anything.
3. **Connect your player** in Settings and allow the macOS Automation prompt.

**If macOS blocks the first launch:** this preview isn't notarized by Apple yet. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to Songcrumb. The [install guide](docs/INSTALL.txt) has checksums and full steps.

YouTube Music needs the browser companion. Pairing takes a minute: see the [setup guide](docs/SETUP.md#set-up-youtube-music).

<details>
<summary><strong>Screenshots of the real app</strong></summary>

<br>
<p align="center"><img src="docs/media/attached-overlay.png" width="560" alt="The native Songcrumb overlay showing original preview lyrics."></p>

| Appearance | Music connections |
| :---: | :---: |
| ![Native appearance settings](docs/media/appearance.png) | ![Native music connection settings](docs/media/music-sources.png) |

Captured from the native app with original sample text and music connections off.

</details>

<details>
<summary><strong>Build from source</strong></summary>

Open **Songcrumb.xcodeproj** in Xcode, choose **Songcrumb → My Mac**, then Run. Set your own development team so macOS Automation permissions stick between builds.

Or build with Apple's Command Line Tools:

```sh
./Scripts/build.sh
open build/Songcrumb.app
```

SwiftUI and AppKit, arm64, zero third-party Swift dependencies. `./Scripts/test.sh` runs the native and browser-companion checks (the companion checks need Node.js). [VERIFICATION.md](VERIFICATION.md) lists what's tested and what still needs a manual pass.

</details>

## Where lyrics come from

Songcrumb looks up lyrics on [LRCLIB](https://lrclib.net), a free community database, or from a licensed provider you configure yourself. It matches on title, artist, album and duration, so coverage and timing depend on what the community has submitted. Songcrumb doesn't pull lyrics out of Spotify, Apple Music or YouTube Music. [Provider details →](docs/SETUP.md)

[Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Verification](VERIFICATION.md) · [Release notes](docs/RELEASE-NOTES.md) · [Changelog](CHANGELOG.md)

Made by **[Akshat Dhabi](https://github.com/akshatdhabi)** for the songs between everything else.

<sub>[MIT licensed](LICENSE). Covers the code, artwork and demo text. Lyrics belong to their rights holders.</sub>
