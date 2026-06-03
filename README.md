# JavaYTD

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/G2G31WKOCN)



A Java Swing GUI front-end for [youtube-dl](https://github.com/ytdl-org/youtube-dl) - download YouTube videos and audio without touching the command line.

![Preview](https://github.com/DavoDC/JavaYTD/blob/master/Preview.png)

## Features
- Paste a YouTube URL and download with one click
- Choose download format (best quality, audio-only, etc.)
- Downloads saved directly to your Downloads folder
- Built-in progress output so you can see what's happening
- Requires `youtube-dl.exe` placed alongside the application

## Setup
1. Download [yt-dlp.exe](https://github.com/yt-dlp/yt-dlp/releases) (the modern successor to youtube-dl) and rename it to `youtube-dl.exe`
2. Place it in the same folder as the JavaYTD executable (`Executable/`)
3. Run `Executable/JavaYTD.exe`
4. Paste a URL, pick a format, and download

> **Note:** The original [youtube-dl](https://github.com/ytdl-org/youtube-dl) still works but is less actively maintained. yt-dlp is the recommended drop-in replacement.

## Tech
- Java (Swing / Nimbus L&F)
- Wraps youtube-dl.exe via process execution
- Built with Launch4J for Windows executable packaging

## Development

**Developed:** June 2020 · Not actively maintained
