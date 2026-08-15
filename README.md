# VideoGrabber

Download video and audio from ~1,750 sites. Windows and macOS.

**[⬇ Download for Windows](../../releases/latest)** — grab `VideoGrabber-2.0.0-portable.exe`,
double-click, done. No install, no Python, nothing else to set up.

## First run

Windows will show a SmartScreen warning because the app is not code-signed:
click **More info → Run anyway**.

You also need **ffmpeg**, which merges video and audio into a single MP4.
Open PowerShell and run:

```powershell
winget install Gyan.FFmpeg
```

Then close and reopen the app. The sidebar shows a green dot when ffmpeg is
found, red when it is missing.

## What it does

- **MP4, fast** — prefers H.264 + AAC so merging is a remux, not a re-encode.
  MP3, M4A and WAV too.
- **Clipboard watch** — copy a link anywhere and it downloads on its own, or
  waits in the queue. Works while the app is in the background.
- **Scan page** — for sites with no dedicated support, it reads the page and
  finds `<video>` tags, HLS/DASH streams and direct `.mp4` links.
- **Pause and resume** that genuinely resumes, rather than starting over.
- **Never downloads the same thing twice**, and auto-files everything into
  folders by site, creator, date or playlist.
- Hover a finished download to play a preview inline.

## Notes

Paste a link like `watch?v=…&list=…` and you get just that video, not the whole
mix. Real playlist and channel links do expand, but anything over 20 videos is
held so one link cannot start hundreds of downloads.

If YouTube says *"Sign in to confirm you're not a bot"*, open Settings →
Network and set **Use cookies from browser** to a browser you are logged into.

DRM-protected services (Netflix, Disney+, Spotify) do not work and cannot —
those streams are encrypted.

## Please

Download things you have the right to download, and respect the terms of the
sites you point it at.
