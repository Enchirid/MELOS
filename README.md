# MELOS

MELOS is an Android music player I built around the way I listen to and organize music. I wanted the app to feel personal without making everyday things like playing a track, managing a playlist, or finding an artist more complicated than they need to be.

It is more than a basic audio player. Playback, downloads, artwork, and the interface are handled by separate parts of the app, so each part can do its job without making the whole experience feel heavy.

## Features

- **Music Library** – Keep your music organized and easy to access.
- **Music Player** – Play music through a background playback service with dedicated audio controls.
- **Playlists** – Create playlists and manage tracks in one place.
- **Downloads** – Download tracks and playlists, with support for concurrent transfers and resuming interrupted downloads.
- **Listening Statistics** – Keep track of listening activity.
- **Library Sync** – Manually sync supported library data when using the sync feature.
- **Audio Effects** – Use the built-in equalizer, reverb, echo, and visualizer features.
- **Customization** – Adjust the app's appearance, themes, navigation, and optional glass interface.

## How it works

MELOS is built for Android using Kotlin. Its main parts work together, but they do not all run through one screen or one process.

### Music playback

Playback is managed by `MelosPlaybackService.kt`, which uses ExoPlayer as its primary playback engine. This lets music continue playing independently of the screen the user is currently viewing.

The service also manages additional audio sessions, including a secondary mixing deck and an optional echo session. Audio effects such as the equalizer and reverb are applied through the app's audio-processing layer, while the visualizers use playback information to display the music visually.

Keeping playback inside a dedicated service means the interface can change without having to rebuild the playback system every time the user moves between screens.

### Downloads

The download system manages more than one transfer at a time. Instead of using a fixed number of simultaneous downloads in every situation, it adjusts its workload based on the current conditions.

It can increase concurrency for playlist downloads, reduce it while music is playing or when the device is under memory or power constraints, refresh expired source information, and back off when a transfer needs to be retried.

Interrupted downloads can be resumed where supported, and completed files go through integrity checks. Download progress and speed are tracked from actual network transfer activity.

### Artwork and interface

Artist artwork is handled through a shared portrait repository and cache. Successful lookups are kept for 24 hours, while failed lookups can be retried after a shorter interval. Duplicate requests for the same artist are avoided when a lookup is already in progress.

The interface uses local preferences for user-selected settings. Its optional glass appearance is rendered with Haze and layered background content, with performance safeguards to keep the effect from becoming unnecessarily expensive.

## Getting MELOS

MELOS is distributed through GitHub Releases.

1. Open the [MELOS Releases page](https://github.com/Enchirid/MELOS/releases).
2. Download the latest APK.
3. Open the APK on your Android device and follow the installation prompts.

If Android asks for permission to install apps from your browser or file manager, allow it to continue.

## Updates

New builds are published on GitHub Releases. MELOS includes an in-app update checker so users can check for a newer version without having to look for the release manually.

## Development

MELOS is an independent project that I develop and maintain. I continue to work on playback, download performance, stability, and the overall experience as the app evolves.

---

**MELOS**  
Made with care.
