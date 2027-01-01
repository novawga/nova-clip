# Nova Clip

A lightweight game clipper for Windows 10 and 11. It keeps the last few seconds
or minutes of your game in a rolling buffer and saves a clip when you press a
shortcut (F8 by default) or say "Nova, clip that".

## Download

**[Download NovaClip.exe](https://github.com/novawga/nova-clip/raw/main/NovaClip.exe)**
(the newest version) and open it. Windows may show "Windows protected your PC" because the app isn't
code-signed: click **More info → Run anyway**.

Nova Clip checks this page for new versions when it opens and asks before
installing one, so you only have to download it once.

## What it does

- Records just your game (found automatically, including any game Windows' Game Bar knows, from the moment it opens): nothing when no game is running, and nothing while you're alt-tabbed out of it
- Pick any app to record too (a browser, Discord, a game it misses), or record only the apps you pick
- Clip length from 5 seconds to 30 minutes
- Shows the last minutes as a tape along the bottom of the window, so you can see
  where the fights were. Click it to save just the part after that
- Your clips on one page, the newest one big: they play when you point at them,
  sorted by game and month, with a search
- A player with one timeline for the picture, your game, your mic, voice chat and
  your kills, where you drag the ends to cut a part out
- Clip quality: Light, Balanced or Sharpest, plus full control over resolution,
  frame rate, encoder and bitrate
- Uses your graphics card's encoder (NVIDIA, AMD or Intel) so games keep their
  frame rate
- Saves your game, your mic and voice chat (Discord) as separate sound tracks
  too, so you can turn any of them off in a clip afterwards
- Sends clips to your phone, and makes share links friends can watch in a browser
- Shows "Playing Nova Clip" as your Discord activity, with the game you're clipping (you can turn it off)
- Voice commands that run offline and ignore your speakers, each with its own
  switch: "Nova, clip that" (it can learn your voice), "Nova, short clip",
  "Nova, mute" / "unmute", "Nova, mute Discord", "Nova, screenshot" and "Nova,
  what time is it"
- "Nova, mute Discord" can press your deafen key, so Discord itself deafens you
- Two microphones if you like: one that's recorded in your clips, and another one
  that listens for the voice commands, each with a live bar in Settings
- Two voice engines: the usual one, and a new one that understands fast talking a
  lot better (Settings → Voice → Voice engine)
- Shortcuts for a clip, a short clip, a screenshot, and muting the game or Discord
- If you turn it on: mutes the game while you're tabbed out, saves a clip by
  itself after several kills in a row (VALORANT and Rainbow Six Siege) or when
  you get loud, and keeps going for a few seconds after you clip
- Experimental: marks your kills on the timeline of VALORANT and Rainbow Six
  Siege clips, so you can jump straight to them. It reads the saved clip and
  never touches the game. Turn it on in Settings → Experimental.
- 21 color themes, each with its own background picture if you want one

## Checking a download

`NovaClip.exe.sha256` is the SHA-256 checksum of `NovaClip.exe`, and
`update.json` tells Nova Clip which version is newest. Nova Clip checks the
checksum automatically when it updates itself.

## Font

The window uses [Mona Sans](https://github.com/github/mona-sans) by GitHub, under
the SIL Open Font License 1.1.

## FFmpeg

Nova Clip includes FFmpeg 8.1.2 (the "essentials" build from
[gyan.dev](https://www.gyan.dev/ffmpeg/builds/)), which is licensed under the
GNU GPL v3. Its source code is available from
[ffmpeg.org](https://ffmpeg.org/download.html) and
[gyan.dev](https://www.gyan.dev/ffmpeg/builds/).

## Speech recognition

The voice commands need a speech engine, which Nova Clip downloads once.
Everything you say stays on your PC.

- **Old** (the one that's used unless you change it): [Vosk](https://github.com/alphacep/vosk-api)
  with its small English model (Apache License 2.0).
- **New**: NVIDIA's
  [Parakeet TDT-CTC 110M](https://huggingface.co/nvidia/parakeet-tdt_ctc-110m)
  speech model ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), in the
  form the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) project made of it,
  and [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT License) to run
  it.
