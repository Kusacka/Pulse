# Pulse user guide

[First song](#play-your-first-song) · [Playlists](#organize-your-queue) · [Styles](#make-a-style) · [Record editor](#design-a-record) · [Sharing](#share-and-import-presets) · [Shortcuts](#default-shortcuts) · [Storage](#move-or-reconnect-a-library)

## Play your first song

1. Extract the entire Windows ZIP into a folder you can write to. Keep **Assets** beside **Pulse.exe** and launch the app. You can decline the offer to make Pulse your default music player.
2. Drag a song or folder onto the window. You can also press **Ctrl+O** to pick files, or right-click **Add** and choose **Add folder…**.
3. In **All songs**, click a track to play it. Click the record or press **Space** to pause and resume. Drag the progress bar or click where you want to jump.
4. Click the flag in the header to change the language. The gear opens **Settings**. Search by name or hover over a setting to read its tip in the right column.

Pulse copies imported tracks into its library. To try one file without importing it, use **Open with → Pulse** in File Explorer. **Single** pauses the main player. Resume there manually when you are ready.

### Choose a view

| Goal | Action |
| --- | --- |
| See the record and the playlist | Choose **Vinyl**. Drag the divider to adjust the playlist width. |
| Keep music controls above another window | Click **Cassette** in the header and click the pin. Fold the list for a smaller player. |
| Fill the display with artwork | Press **F11** or double-click the Vinyl background. Move the pointer to the top or bottom edge for controls. Rest it at the left edge for the playlist. Press **Esc** to leave full screen. |

## Organize your queue

- **Create a playlist.** For the full page, choose **Playlists → New playlist** in the top bar. To stay in the sidebar, choose **All playlists → Create**. Enter a name and confirm.
- **Add songs.** In **All songs**, choose **Select**, mark songs and use **Add to playlist**. For one track, right-click its row. Click a custom playlist title to rename it.
- **Find a track.** Type in **Search playlist** to filter the current list. Press **Ctrl+J** or click the cover in the bottom bar to jump back to the current song.
- **Shuffle.** The current song moves to the top. The rest of the playlist is mixed. Each playlist remembers its own sort, shuffle and repeat choices.
- **Play next.** Click the list-and-triangle icon just left of a song’s heart. That song moves below the current track. Shuffle switches off and the remaining tracks keep their order.
- **Find the real file.** Right-click a song and choose **Show song in File Explorer**. The folder button under **All songs** opens the stored files. Under other playlists it opens a folder of shortcuts.

Removing a song from a playlist keeps the stored file. Deleting it from storage affects the whole library.

## Make a style

A **style** sets the colors and backgrounds. Pulse remembers the background and effects you last used with it. A **preset** lets you recall or share the whole design, including the record, label and prints.

### 1. Start with a palette

Click the gear, choose **Appearance** and scroll past **Volume control** to **Styles**. Select a built-in style you like. Click **New style** below the style list to start with its colors. Name your version **Moon Garden** and check **Light interface**.

Click a swatch to choose a color or replace the six characters on the right. Leave out the `#`. Try these values from top to bottom.

| Field | Moon Garden | What to look for |
| --- | --- | --- |
| Color 1 | `FCE5EC` | Pale highlights and a faint tint on light panels |
| Color 2 | `B03277` | Raspberry accents on selected controls, hearts and sliders |
| Color 3 | `6A43A8` | Violet in the record glow, gradients and light cards |
| Color 4 | `47235F` | Deep plum in playlist artwork and the edges of light panels |

<!-- gallery -->

![The Custom style window with Moon Garden, four color fields, Light interface checked and two backgrounds selected](screenshots/custom-style.png)

<!-- /gallery -->

**For a night drive**, leave **Light interface** off. Try `A1EEFF`, `26D8F2`, `985FFF` and `32366A` with a night skyline. A bright second color helps the selected buttons stand out against dark panels.

### 2. Add a background and save

1. Click **Add backgrounds**. To match the example, open the folder containing **Pulse.exe**, then **Assets → Scenes**. Hold **Ctrl** and select **sakura.jpg** and **sakura2.jpg**. Or pick one or more images of your own.
2. Check the count beside **Backgrounds**. **Clear** empties the selection so you can choose again. You need at least one image.
3. Click **Save**. Pulse copies the images into the active library and applies the new style. You can find it again under **My styles**.
4. Under **Backgrounds**, click the thumbnail you want. The first cherry blossom image gives the view below. Switch to another style and back to recall your choice.

<!-- gallery -->

![Moon Garden applied to Vinyl with a blossom landscape, plum lettering and pink playback controls](screenshots/moon-garden.png)

<!-- /gallery -->

**Choosing an image.** Start with a 1920 × 1080 landscape. Keep the middle quiet so the record can cover it. Put the main subject off to one side and leave room for cropping. Pulse accepts PNG, JPEG, WebP and GIF images. Each background must fit within 24 MiB, 20 megapixels and 8192 pixels on either side. Use still images for predictable results.

### 3. Choose how it moves

Play a song and open **Settings → Effects and text**. Try **Petals** with Moon Garden or **Neon trails** with a city skyline. Use **Density** for the number of particles, **Brightness** for the glow, **Pulse** for how strongly effects react and **Speed** for movement. Click **Preview** to see the result.

<!-- gallery -->

![Style effects, motion sliders and the Preview button in settings](screenshots/effects.png)

<!-- /gallery -->

Leave **Adaptive** on for automatic timing. You can also choose **30 FPS** or **60 FPS** for a fixed target, or **Reduce motion** for a calmer view.

### 4. Keep a version you can share

Open **Appearance → Your atmosphere → Create**. Select your style under **Style & scene**. You can keep the current record or [customize it](#design-a-record). Choose **Save and return** and name your preset. If you already have a preset open, choose **Save as…** to make a separate version.

Under **Appearance → Presets**, right-click the new preset and choose **Export**. Send the resulting `.pulsepreset` to a friend. It includes your custom backgrounds, so review every image in the style before sharing. [Learn how to import a preset](#share-and-import-presets).

## Design a record

Open **Settings → Appearance → Your atmosphere → Create**.

1. Use **Style & scene** to choose a background, then open **Record**. Pick a vinyl color or use **Vinyl color** for your own.
2. For a gradient, select **Linear** or **Radial**. Set the two colors and drag the handles on the record. A radial gradient starts at the center by default.
3. Choose a **Center label**, upload a square icon or change **Label color**. At 100% speed, a song with 120 beats per minute turns the record once every six seconds.
4. Pick a design under **Prints**. If the record is turning, click **Stop**. Drag the print into place. Try **Follow rim** for a long design. Flip or resize it, adjust the glow and click **Spin** to see it move.
5. Drag a layer by its grip to change the order. The eye hides it. With an unlocked layer selected, use **Ctrl+C**, **Ctrl+V** or **Delete**. Use the undo and redo icons to try changes.
6. For animated prints, use **Animate**, **Run on pause** and **All GIFs**. **Freeze animation** saves a still look for the player.
7. Click **Save and return** and give the preset a name. Editing an existing preset updates it. Use **Save as…** to keep both versions.

<!-- gallery -->

![The record editor with the vinyl controls on the left and print layers on the right](screenshots/record-editor.png)

<!-- /gallery -->

### Artwork suggestions

| Item | Suggested size | Tip |
| --- | --- | --- |
| Background | 1920 × 1080 JPG or PNG, around 2 MB | Keep important details away from the cropped edges. |
| Center label | 512 × 512 PNG, around 1 MB | Center the symbol with space around it. |
| Print | 1024 × 1024 transparent PNG, around 2 MB | Leave the center free for the label. |
| Animated print | GIF, around 6 MB | A short loop keeps the preset small. |

The editor’s **Prompt** button copies an image prompt. Replace the subject with your idea and use it in your preferred image tool. You can also use your own artwork directly.

## Share and import presets

**Export a look.** Go to **Settings → Appearance → Presets**, right-click the saved design and choose **Export**. A `.pulsepreset` file carries the look and its custom assets. To share the print layers separately, use **Export** in the record editor for a `.pulseprint` file.

**Try someone else’s design.** If the download is a ZIP, extract it first. Use **Import** beside **Presets** or drop the `.pulsepreset` onto Pulse. Open the record editor to import a `.pulseprint`.

<!-- gallery -->

![The preset drawer in Vinyl with saved designs](screenshots/presets.png)

<!-- /gallery -->

Keep the total artwork below 128 MiB for export. If the preset is too large, use smaller images or fewer backgrounds.

[Visit the preset exchange](https://github.com/Kusacka/Pulse/issues/2). Share only artwork you may distribute. Keep personal files, library folders and screenshots with private details out of your post.

## Sound and playback

Choose **Outputs** to select a Windows device. Open **Settings → Sound** to choose its profile, volume leveling and starting volume. You can listen while adjusting the sound.

Under **Appearance → Volume control**, choose a slider, knob, needle meter or another control. Drag it, use the mouse wheel over the record or its background, or click the volume number and press **Enter** after typing.

## Default shortcuts

| Key | Action |
| --- | --- |
| **Space** | Play or pause |
| **Page Up** / **Page Down** | Previous or next song |
| **←** / **→** | Seek back or forward five seconds |
| **S** / **R** | Toggle shuffle or cycle repeat |
| **Ctrl+O** / **Ctrl+J** | Add files or find the current track |
| **F11** | Enter or leave full screen |

Go to **Settings → Controls** to reorder playback buttons or change their keys. Click a key and press the replacement. **Esc** cancels.

<!-- gallery -->

![Playback controls with reorder handles and editable shortcut keys](screenshots/controls.png)

<!-- /gallery -->

## Move or reconnect a library

The default **Library** folder sits beside **Pulse.exe**. For a portable move, close Pulse and move the entire folder containing the program. Back up your library before an update.

Under **Settings → General → Library storage → Change folder**, choose one of the following.

- **Copy all** starts with an empty folder. It copies your songs, playlists and appearance, then switches to the new library. The old copy stays where it was.
- **Connect** opens a Pulse library containing `state.json`. It keeps the two libraries separate.
- **Default folder** returns to the library beside the app. If that library already exists, you will see its own saved state.

Changing libraries stops playback. A custom location is remembered in `Pulse.storage.json` beside the program. If an external drive is missing, cancel the startup prompt, reconnect the drive and reopen Pulse. Keep that file and your library private.

## Optional online features

**Find a song** searches online catalogs. Click a cover to preview a result. Use **+** and choose a playlist to add it. Download availability depends on the provider. Check the source and license in the track menu.

**Identify a song** uses the waveform icon in search. Choose system audio or microphone. Pulse sends ten seconds of the selected source to AudD. Only use this with audio you are comfortable sharing. Microphone capture pauses the player until you resume it.

**AI assistant access** is off by default. If you use an MCP client, enable it in **Settings → General**, copy the TOML or JSON settings into your client and keep Pulse open. A connected client can change appearance without another confirmation. Turn it off when finished.

[Known limitations](Roadmap.md#known-limitations) · [Back to Pulse](../README.md)
