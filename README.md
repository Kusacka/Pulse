# Pulse

**A free music player for Windows. Use your own photos as backgrounds, design your record and watch it spin to the beat.**

[**Download Pulse v1.0 for Windows x64 (ZIP, 20.1 MiB)**](https://github.com/Kusacka/Pulse/releases/download/v1.0/Pulse-v1.0-windows-x64.zip) · [Release notes and SHA-256](https://github.com/Kusacka/Pulse/releases/tag/v1.0)

Play local music offline without an account, ads or a subscription. Pulse starts in English. Click the flag in the top bar to switch to Russian.

<!-- gallery -->

![Pulse in Vinyl view with a pair of koi framing the record, an amber mountain scene and the playlist on the left](docs/screenshots/vinyl.png)

<!-- /gallery -->

[Create a style](#create-your-own-style) · [Share a preset](#save-and-share-a-preset) · [Playlists](#organize-your-music) · [Sound](#set-up-sound-and-controls) · [User guide](docs/Guide.md) · [Roadmap](docs/Roadmap.md)

## Play your first song

1. Extract the entire ZIP into a folder where you can save files. Keep **Assets** beside **Pulse.exe**.
2. Open **Pulse.exe** and drag a song or folder into the window. You can also press **Ctrl+O** to pick files.
3. Click a song in **All songs**. Click the record or press **Space** to pause and resume.

To play a file without copying it into your library, use [Single](#three-ways-to-listen).

## Create your own style

A **style** sets the colors and backgrounds. A **preset** saves the style together with the record, center label, prints and effects. For example, use the same style for two presets. Keep a plain black record for work and switch to moving koi on white vinyl for full-screen playback.

### 1. Pick colors and backgrounds

Pulse includes **11 styles**. Try **Amber** for a mountain sunset, **Sakura** for a light interface or **Night run** for a neon city. Choose a style you like. Pulse fills in its colors when you click **New style**.

**Try Moon Garden** with the two blossom images included in the download.

1. Click the gear and go to **Appearance → Styles → New style**. Enter **Moon Garden** and turn on **Light interface**.
2. Click the color squares to pick your own shades or enter the four codes below without the `#`.
3. Click **Add backgrounds**. Open **Assets → Scenes** beside **Pulse.exe**. Hold **Ctrl** and select **sakura.jpg** and **sakura2.jpg**.
4. Click **Save**. Pulse applies the style and lists it under **My styles**. Click a thumbnail under **Backgrounds** to change the scene.

| Field | Moon Garden | Where you’ll see it |
| --- | --- | --- |
| Color 1 | `FCE5EC` | Pale pink highlights and a light tint on panels |
| Color 2 | `B03277` | Raspberry hearts, sliders and selected buttons |
| Color 3 | `6A43A8` | Violet glow around the record |
| Color 4 | `47235F` | Plum outlines on light panels and shading on playlist covers |

<!-- gallery -->

| Choose the colors and backgrounds | See Moon Garden in the player |
| --- | --- |
| [![Custom style form with four colors and two backgrounds](docs/screenshots/custom-style.png)](docs/screenshots/custom-style.png) | [![Moon Garden with a black record, pink controls and purple glow](docs/screenshots/moon-garden.png)](docs/screenshots/moon-garden.png) |

<!-- /gallery -->

**Using your own photos?** Add at least one background. Try a 1920 × 1080 image with the main subject off to one side. The record covers the middle. Pulse copies the images into your library and remembers which background you last selected for each style.

### 2. Choose what moves

Play a song and open **Settings → Effects and text**. Try **Petals** with Moon Garden or **Neon trails** with Night run. Adjust how many particles appear, how bright they are, how fast they move and how strongly they pulse. Click **Preview** to check the result. Pulse remembers these settings for each style.

For less movement, turn on **Reduce motion**. You can also change the title size, show the album or hide file details. Try **High contrast** if the title is hard to read over a photo.

### 3. Design the record

Open **Settings → Appearance → Your atmosphere → Create**. Use **Style & scene** to pick the background, then switch to **Record**.

- **Vinyl color** offers a solid color or a blend of two colors. Choose **Linear** for a fade across the record or **Radial** for a fade from the center outward. Drag the two points on the record to adjust it.
- **Center label** lets you choose a symbol or upload a square image. Use **Label color** to change the center independently of the vinyl.
- **Prints** are pictures you place on the vinyl. Choose one of six built-in designs or add a transparent PNG or animated GIF. If the record is turning, click **Stop** before dragging the print into place. Click **Spin** to check it in motion.
- **Layers** let you move, resize, rotate and mirror each print separately. Drag a layer by its grip to change which print appears on top. Try **Follow rim** to curve a long design around the edge.

<!-- gallery -->

![Record editor showing a white vinyl record with a curved Kitsune print, color controls and print layers](docs/screenshots/record-editor.png)

<!-- /gallery -->

The bars around the rim respond to the music. The record follows the song’s tempo. With **Rotation** at 100%, one turn takes 12 beats, or six seconds at 120 beats per minute. Choose **Freeze animation** to keep the picture still while the music plays.

## Save and share a preset

Click **Save and return** and give your preset a name. Leaving the editor with **Back** discards unsaved changes.

Open **Appearance → Presets** or click the grid icon on the right of Vinyl. Click a preset to apply it. Right-click and choose **Edit** to make changes. Use **Save and return** to update it or **Save as…** to keep both versions.

| What you want to share | How to export it | How to open it |
| --- | --- | --- |
| The whole look, including custom backgrounds | In **Appearance → Presets**, right-click the preset and choose **Export**. | Drop the `.pulsepreset` file onto Pulse. |
| Just the print layers | Click **Export** in the record editor. | Drop the `.pulseprint` file into the editor. |

Before sharing, check **all backgrounds** in your custom style. The preset includes each one, even if it’s hidden from view. Your songs and playlists stay on your computer.

[Share a design or try someone else’s preset](https://github.com/Kusacka/Pulse/issues/2) · [See recommended image sizes](docs/Guide.md#artwork-suggestions)

## Three ways to listen

<!-- gallery -->

| Full-screen Vinyl | Cassette |
| --- | --- |
| ![Night run in full screen with neon lighting and a centered record](docs/screenshots/night-run.png) | <img src="docs/screenshots/cassette.png" width="216" alt="Compact Cassette player with the playlist open"> |

<!-- /gallery -->

- **Vinyl** puts your playlist beside the record. Press **F11** or double-click the background for full screen. Move the pointer to the top or bottom edge for controls. Rest it at the left edge for the playlist. Press **Esc** to return.
- **Cassette** fits beside other windows. Pin it on top and fold the track list to save space. Click **Vinyl** to return to the large player.
- **Single** plays a file directly from its folder. In File Explorer, right-click the file and choose **Open with → Pulse**. Pulse pauses Vinyl or Cassette and keeps your place until you resume playback.

## Organize your music

**Create a playlist.** Choose **Playlists → New playlist** in the top bar or **All playlists → Create** in the sidebar. Enter a name. In **All songs**, click **Select**, mark the songs you want and choose **Add to playlist**.

**Unsorted** lists songs you haven’t put in a playlist. It leaves out favorites, so you can work through the rest of your library.

**Choose what plays next.** Each playlist remembers its own sort order, shuffle and repeat settings. Shuffle puts the current song first and mixes the rest. To hear a specific song next, click the list icon with a triangle beside its heart. Pulse places it below the current song, turns off shuffle and keeps the remaining songs in order.

**Search a long list** by title, artist or composer. Press **Ctrl+J** or click the cover in the bottom bar to jump back to the current song.

## Set up sound and controls

Select a device under **Outputs**, then open **Settings → Sound**. Set a lower starting volume for headphones than for speakers. Choose from nine sound profiles, including **Vocals**, **Rock** and **Night**, or make your own. Try **Volume leveling** to soften jumps between loud and quiet passages. Pulse remembers these choices for each device.

<!-- gallery -->

| Effects and text | Playback controls |
| --- | --- |
| [![Particle choices, motion settings and title size](docs/screenshots/effects.png)](docs/screenshots/effects.png) | [![Playback buttons and their keyboard shortcuts](docs/screenshots/controls.png)](docs/screenshots/controls.png) |

<!-- /gallery -->

- **Appearance** offers eight volume controls, including a slider, a knob and a needle meter. Scroll over the record to adjust the volume or click the number to type an exact value.
- In **Controls**, choose **Vinyl** or **Cassette**. Drag buttons into a new order, hide the ones you rarely use or click a key to change its shortcut. Each view has its own layout.
- Turn on **Waveform for local files** to see loud and quiet sections on the progress bar.

## Where your music goes

By default, Pulse stores music in **Library → Music** beside **Pulse.exe**. A song in three playlists still uses one stored copy. The folder button under a playlist opens its shortcuts. In **All songs** it opens the stored files. To find a specific file, right-click its song and choose **Show song in File Explorer**.

With the default storage location, you can close Pulse and copy the whole Pulse folder to another PC. To keep music on a separate drive, open **Settings → General → Library storage → Change folder**. **Copy all** copies the library into an empty folder and leaves the original intact. **Connect** opens an existing Pulse library.

**Supported file types** include MP3, FLAC, WAV, OGG, Opus, AAC, M4A, AIFF and WMA. Support can vary with the audio inside the file. WMA requires Windows Media components and an unprotected file.

## Optional online features

**Find a song** searches Audius and Openverse by title or artist. Click a cover to listen. Use **+** to choose a playlist. Downloads depend on the source. When available, the track menu links to the original page and license.

**Identify a song** by clicking the waveform icon in search. Choose your microphone or computer audio. Pulse sends ten seconds of that audio to AudD. Choosing the microphone pauses playback until you resume it. Both online features are still in testing. [Read the known limitations](docs/Roadmap.md#known-limitations).

## About Kusa Works

I’m Kusacka. I wanted to bring back the feeling of a music player I loved as a kid. I decide how Pulse should look and work, test each version and suggest changes. ChatGPT writes the code and creates the artwork.

[Support me on Boosty](https://boosty.to/kusacka) to help cover the tools I use. I plan to open a Discord community soon for sharing presets and discussing improvements.

[Vote for the next language](https://github.com/Kusacka/Pulse/issues/1) · [Report a bug](https://github.com/Kusacka/Pulse/issues/new) · [See what’s planned](docs/Roadmap.md)
