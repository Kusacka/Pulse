# Pulse

**A free Windows music player that lets you design your own turntable.**

[**Download Pulse v1.0 for Windows x64 (ZIP)**](https://github.com/Kusacka/Pulse/releases/download/v1.0/Pulse-v1.0-windows-x64.zip) · [Pre-release notes and SHA-256](https://github.com/Kusacka/Pulse/releases/tag/v1.0)

Extract the whole ZIP to a writable folder and open **Pulse.exe**. Pulse starts in English. You can switch to Russian in the header. Local music works offline, with no account, ads or subscription.

<!-- gallery -->

![Pulse in Vinyl view with a pair of koi framing the record, an amber mountain scene and the playlist on the left](docs/screenshots/vinyl.png)

<!-- /gallery -->

[Create a style](#create-your-own-style) · [User guide](docs/Guide.md) · [Preset exchange](https://github.com/Kusacka/Pulse/issues/2) · [Vote for a language](https://github.com/Kusacka/Pulse/issues/1) · [Roadmap](docs/Roadmap.md)

## Create your own style

Start with a favorite photo. Pick four colors from it, put your record in the middle and choose what moves to the music. You can keep several backgrounds in one style and switch between them without rebuilding the palette.

**Try Moon Garden** with the files already in the download.

1. Click the gear and open **Appearance → Styles → New style**. Name it **Moon Garden**.
2. Turn on **Light interface**. Enter `FCE5EC`, `B03277`, `6A43A8` and `47235F` in order, or click the swatches to pick your own colors.
3. Click **Add backgrounds**. In the **Assets → Scenes** folder beside Pulse.exe, choose **sakura.jpg** and **sakura2.jpg**. Click **Save**, then pick a thumbnail under **Backgrounds**.

<!-- gallery -->

| Choose the colors and backgrounds | See Moon Garden in the player |
| --- | --- |
| [![Custom style form with four colors and two backgrounds](docs/screenshots/custom-style.png)](docs/screenshots/custom-style.png) | [![Moon Garden with a black record, pink controls and purple glow](docs/screenshots/moon-garden.png)](docs/screenshots/moon-garden.png) |

<!-- /gallery -->

**Add motion.** Open **Effects and text**, choose **Petals** and click **Preview**. Adjust the density, glow and speed while a song plays. Pulse remembers the background and effects for each style.

**Design the record.** Go to **Appearance → Your atmosphere → Create**. Drag two handles to shape a gradient, choose a center label and layer prints around it. **Follow rim** bends a long design around the record. Try a transparent PNG for still artwork or a GIF for motion.

<!-- gallery -->

![Record editor showing a white vinyl record with a curved Kitsune print, color controls and print layers](docs/screenshots/record-editor.png)

<!-- /gallery -->

**Keep it or share it.** A style gives you the colors and backgrounds. A **preset** also keeps the record, label, prints and effects together. Choose **Save and return**, give the preset a name, then right-click it under **Appearance → Presets** and choose **Export**. Send the `.pulsepreset` file to a friend or post it in the [preset exchange](https://github.com/Kusacka/Pulse/issues/2). Your music stays on your computer.

[Follow the illustrated guide](docs/Guide.md#make-a-style) for color choices, image sizes and a second palette for a night drive.

## Three ways to listen

<!-- gallery -->

| Full-screen Vinyl | Cassette |
| --- | --- |
| ![Night run in full screen with neon lighting and a centered record](docs/screenshots/night-run.png) | <img src="docs/screenshots/cassette.png" width="216" alt="Compact Cassette player with the playlist open"> |

<!-- /gallery -->

| View | When to use it |
| --- | --- |
| **Vinyl** | Browse playlists beside the record. Press **F11** for a full-screen visualizer and move the pointer to an edge to bring the controls back. |
| **Cassette** | Keep a small player above other windows while you work. Pin it, fold the song list or open it to change the queue. |
| **Single** | Open one file from File Explorer. Pulse pauses the main player and keeps your place, so you can resume when you are ready. |

## Everyday controls

- **Keep your queue in order.** Each playlist remembers its own sort, shuffle and repeat choices. Play a song next without scrambling the rest. Press **Ctrl+J** to find the current track.
- **Set up each audio output.** Choose a sound profile, volume leveling and a starting volume for each device. Pick one of eight volume controls, from a thin slider to a needle meter.
- **Change the controls themselves.** Rearrange playback buttons, hide ones you rarely use and assign your own keys. Search settings by name to get there quickly.
- **Take your library with you.** Pulse copies imported music into its own folder. A track can belong to several playlists without needing a copy for each one. Close Pulse and move the whole folder, or choose a separate storage location.

Online search and song identification are preview features. Read [what works and what still needs testing](docs/Roadmap.md#known-limitations) before using them.

## About Kusa Works

I’m Kusacka. I wanted to bring back the feeling of a player I loved as a kid. I decide how Pulse should look and work, test each version and refine it. ChatGPT writes the code and creates the artwork.

If you enjoy Pulse, [support me on Boosty](https://boosty.to/kusacka). It helps pay for the tools I use. The player is free, and there are no ads.

**Discord is coming soon.** Until then, [share a preset](https://github.com/Kusacka/Pulse/issues/2), [vote on translations](https://github.com/Kusacka/Pulse/issues/1) or [report a bug](https://github.com/Kusacka/Pulse/issues/new).
