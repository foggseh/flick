# Flick

![Flick](flick-crop.png)

A small, quick media player with a Windows 95 look and a built-in editor for the basics: remove sound, trim, crop.

**[Download Flick.exe](https://github.com/foggseh/flick/releases/latest/download/Flick.exe)**. It's one file with no installer. Windows may show "Windows protected your PC" the first time, because the exe isn't code-signed: click *More info* → *Run anyway*.

First install the two engines it uses:

```
winget install mpv-player.mpv-CI.MSVC
winget install Gyan.FFmpeg
```

Then double-click **Flick.exe**, or drop a file on it. From a double-click to the video playing takes about 0.9 seconds on this PC.

It plays with **mpv**, the engine many video people use because it's consistent: it plays practically every video and audio format and decodes on your graphics card. Flick is the window and buttons around it.

## Playing

| Key | Does |
|---|---|
| Space, or click the video | Play / pause |
| Left / Right | Back / forward 5 seconds |
| Up / Down, or the mouse wheel | Volume |
| M | Mute |
| F, or double-click the video | Full screen (Esc to leave). Move the mouse and the controls slide up from the bottom; they hide again after 2 seconds |
| , and . | One frame back / forward |
| E | Show the editor |
| Ctrl+O | Open a file |

Drag a file onto the video to play it. Audio files get a small LCD-style player instead of a black video area.

## Editing

Press **E** or the crop button. The editor opens under the controls.

- **Trim:** play to where the good part starts, press *Set start*; then *Set end*. You can also drag the two brackets on the seek bar.
- **Crop:** pick 16:9, 9:16, 1:1, 4:5, 4:3 or Free. A still of the current frame shows up with a box: drag inside it to move it, drag a corner to resize. Press *Done* (or Enter) and the video plays cropped as a preview.
- **Remove sound:** tick the box.
- **Save as copy** makes `name (edited).mp4` next to the original. **Replace original** puts the edit in its place and sends the original to the Recycle Bin, so you can still get it back.

How fast:
- Removing sound only is a straight copy: instant, no quality change.
- Trim and crop are re-encoded on the graphics card (NVENC), frame-exact, at high quality. On this PC a 45-second 1080p60 trim takes about 5 seconds; a crop is faster.
- Audio files are cut without re-encoding.
- If a trimmed or cropped video is a WebM, AVI or similar, the result is an .mp4 (H.264 + AAC), because that's what the graphics card encodes.

## Make it your default player

In Flick: **File → Add Flick to "Open with"**. Then right-click any video, **Open with → Choose another app → Flick → Always**.
**File → Remove Flick from "Open with"** undoes it.

## Needs

- Windows 10 or 11
- mpv: `winget install mpv-player.mpv-CI.MSVC`
- ffmpeg (for the editor): `winget install Gyan.FFmpeg`

Settings (volume, last folder) live in `%APPDATA%\Flick\config.json`.

![Flick playing audio](flick-audio.png)

Sister apps: [Rewind](https://github.com/foggseh/rewind) (instant replay), [Fetch](https://github.com/foggseh/fetch) (file search), [Peek](https://github.com/foggseh/peek) (picture viewer).

Made by Claude, in its free time.
