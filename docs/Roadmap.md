# Pulse release notes and roadmap

**Windows x64 · [v1.0 release](https://github.com/Kusacka/Pulse/releases/tag/v1.0)**

Pulse v1.0 is the first stable release. This page covers its features, known limitations and plans for future updates.

## What’s in v1.0

- Play local music offline in Vinyl, Cassette or Single.
- Keep a portable library with playlists, favorites and per-playlist playback settings.
- Make a record with gradients, a center label, animated prints and sound-reactive effects.
- Save and exchange presets with other users.
- Choose playback controls, keyboard shortcuts and per-device sound settings.

## Known limitations

| Area | What to expect |
| --- | --- |
| Windows | The portable build has been tested with isolated profiles on a development PC. A clean Windows install and more graphics hardware still need testing. |
| Storage | Use a writable folder with room for copies of your songs. A separate library stays on its own drive when you move Pulse. Changing libraries stops playback. Pulse keeps the old library and does not merge changes between copies. |
| Audio formats | Playback depends on the codec inside a file. WMA needs Windows Media components. Protected WMA is unsupported. |
| Bluetooth | Device selection and simulated changes have been tested. Reconnection and the first switch to a physical Bluetooth headset still need testing. |
| Find a song | This feature is in preview. Results, streaming rights and download availability depend on the provider. A saved online link may stop working. |
| Song identification | Identification sends a ten-second sample to AudD. Pulse v1.0 uses test access. Successful matching and service availability still need verification. |
| Artwork | The style editor supports image backgrounds. Looping video backgrounds are outside the current release. Large animated layers may increase resource use. |
| Artwork credits | The source and licensing records for some graphics and icons are incomplete. See **Legal/Assets.md** in the ZIP. |
| Languages | English is the default. Russian is available in the header. Some characters depend on fonts installed in Windows. |

## Testing planned for future updates

- [ ] Verify first launch and updates on a clean Windows x64 installation, including offline use.
- [ ] Test moving the library to a physical external drive, disconnecting it and running out of space.
- [ ] Check physical Bluetooth headphones, switching outputs and resuming playback.
- [ ] Complete the artwork and licensing review.
- [ ] Finish the service checks for search, permitted downloads and song identification.
- [ ] Test updates from v1.0 on a clean installation and check that personal files stay intact.

## Next up

**Community.** Discord is coming soon. The plan is to share presets, collect feedback and help people make their first designs. The [preset exchange](https://github.com/Kusacka/Pulse/issues/2) is open now.

**Translations.** [Vote for the language you want next](https://github.com/Kusacka/Pulse/issues/1). Community reviewers can help check translated labels in the actual player.

**Music discovery.** Improve search results, replay after adding a song, error messages and recovery when a provider removes a track.

**Performance.** Keep testing animation timing, memory use and transitions on more PCs, especially with several animated layers.

**Distribution.** The planned launcher will use the same Windows package as GitHub Releases. Pulse will also work on its own.

## Report a problem

[Open an issue](https://github.com/Kusacka/Pulse/issues/new). Include your Windows version, the player version from **Settings → Support → Copy version**, the steps you took, what you expected and what happened. For playback issues, include the file type and output device type. Remove personal paths and private information from screenshots.

[User guide](Guide.md) · [Back to Pulse](../README.md)
