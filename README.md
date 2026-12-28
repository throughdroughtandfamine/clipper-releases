# Clipper

"Clip saved" pop-ups for the OBS replay buffer and NVIDIA Instant Replay, a clip library you can search by
day, quick look with sound, a trim window, merging, one-click copy to Discord, and bookmarks for your
recordings. Windows 10 / 11.

## Download

**[Get the latest version](https://github.com/throughdroughtandfamine/clipper-releases/releases/latest)**

Download `Clipper.<version>.Setup.exe`, run it and click Install. It installs for your Windows account only
(no admin), adds Desktop and Start menu shortcuts, and starts Clipper.

Windows may say "Windows protected your PC" because the app isn't code-signed: click **More info**, then
**Run anyway**.

Once installed, Clipper keeps itself up to date: it downloads new versions in the background (never while a
game is in front), checks them, and installs when you click **Restart** or the next time it starts. If a new version can't start on your PC,
starting Clipper a third time puts back the one that worked.

## The first start

Clipper finds OBS or NVIDIA's app by itself, checks that replays are on, and waits for your first clip. If OBS
isn't ready, click **Set up** and close OBS for a moment: Clipper turns on what it needs and opens OBS again.

You need OBS Studio 28 or newer, or NVIDIA's app. To do it by hand in OBS:

1. Settings > Output > Replay Buffer: enable it. Settings > Hotkeys: give "Save Replay" a key.
2. Tools > WebSocket Server Settings: tick "Enable WebSocket server".

## NVIDIA Instant Replay

Clips saved with NVIDIA's Instant Replay (Alt+F10) get the same pop-up, library and trim window; Clipper
finds NVIDIA's videos folder by itself. Only using NVIDIA? Turn OBS off at the top of Settings.

## Games and anti-cheat

Clipper doesn't touch games: it doesn't open game processes, read their memory, inject anything, look at
their windows, capture the screen or hook the keyboard or mouse, and it installs no driver. While a
fullscreen game is in front only the sound plays; pop-ups wait until you leave the game.

## Uninstall

Windows Settings > Apps > Installed apps > Clipper > Uninstall. Your clips are never touched.

---

This repository only hosts Clipper's downloads.
