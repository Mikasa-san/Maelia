<p align="center">
  <img src="assets/icon.png" width="160" alt="Maelia icon">
</p>

<h1 align="center">Maelia</h1>

<p align="center">
  A YouTube toolbar for Safari on the Mac: downloads, playback tools and viewing options, right under the player.
</p>

<p align="center">
  <a href="https://github.com/Mikasa-san/Maelia/releases/latest"><b>Download the latest release</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Mikasa-san/Maelia/issues">Report an issue</a>
  &nbsp;·&nbsp;
  <a href="https://paypal.me/hitoris">Donate</a>
</p>

---

Maelia is a Safari extension for macOS. It adds one tidy toolbar under every YouTube video. Everything
happens inside your browser: there is no account, no server in between and no tracking.

## Features

### Downloads
- **Video** from 144p up to **1440p (2K) and 2160p (4K)**, including **HDR** versions, saved as MP4.
- **Audio only** as **MP3** (64 to 320 kbps) or as M4A with the original sound.
- **Cut before saving**: set a From and To time to keep only part of the audio.
- **Audio languages**: on videos with dubbed tracks, the original language is used by default and
  every other track can be chosen from a list, or Maelia can ask each time.
- **Subtitles** in SRT, WebVTT, TTML or SRV3, including auto-generated and auto-translated languages.
- **Thumbnails** in three sizes, and **screenshots** of the current frame (PNG or JPEG).
- File names follow your own pattern (title, quality, channel, video ID).

### Playback tools
- **Loop** a whole video or just a section between two points.
- **Speed** control with fine steps, a starting speed for every video, and Shift + scroll to change it.
- **Playback quality** chosen automatically on each video.
- **Volume boost** up to 400%.
- **Cinema mode** that dims the page around the player, and **Picture in Picture**.

### Picture and colours
- Brightness, contrast, saturation, grayscale, sepia, invert, blur, rotate and mirror for the video.
- Your own colour, or a two-colour gradient, for the progress bar.

### Page clean-up
- Hide comments, suggested videos, Shorts, end-screen cards or live chat.
- Open Shorts in the normal player, open the description automatically, choose how many videos
  appear per row, and add your own CSS.

### Controls
- All options are available both on the YouTube page and from the Maelia icon in the Safari toolbar.
- The toolbar icon also switches Maelia on and off.
- Light and dark appearance follow YouTube.

## Requirements

- A Mac with Apple silicon (M1 or later)
- macOS 13 or later, with a current version of Safari

## Install

1. Download `Maelia-1.0-arm64.zip` from the [latest release](https://github.com/Mikasa-san/Maelia/releases/latest) and unzip it.
2. Move **Maelia.app** to your Applications folder and open it once.
3. In Safari, open **Settings > Extensions** and switch on **Maelia Extension**.
4. Open any YouTube video. When Safari asks, allow Maelia on `youtube.com`.

The toolbar appears under the player.

## Good to know

- 1440p, 2160p and HDR files use the VP9 or AV1 video formats. Safari, VLC and IINA play them;
  QuickTime Player does not.
- A long 4K video is assembled in memory before it is saved, so very large files need free RAM.
- Videos that need you to be signed in (age-restricted, members-only, private) work when you are
  signed in to YouTube in Safari.
- YouTube changes often. If something stops working, please
  [open an issue](https://github.com/Mikasa-san/Maelia/issues): in Maelia's Options on the YouTube
  page, use the copy-log button and paste the log into your report.

## Support the project

Maelia is free. If it is useful to you, a donation helps keep it working:
**[paypal.me/hitoris](https://paypal.me/hitoris)**

## Credits

- Created and maintained by **[Mikasa-san](https://github.com/Mikasa-san)**
- Designed and written together with **Claude**, the AI model by [Anthropic](https://www.anthropic.com)

Maelia includes open-source components by other authors (the yt-dlp EJS solver, Mediabunny,
googlevideo, BgUtils and lamejs). Their licences and source locations are listed in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Please use it responsibly

Maelia is meant for saving content you have the right to keep, such as your own uploads or videos
whose licence allows it. Respect the rights of creators and YouTube's terms of service. Maelia is
not affiliated with, endorsed by or connected to YouTube or Google.
