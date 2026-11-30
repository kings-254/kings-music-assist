# KINGS Music Assist — Android starter v0.2.0

This is an original Android project scaffold with:
- Dark, VidMate-inspired browsing layout and DJ KINGS branding.
- Platform shortcut buttons (not yet connected to provider search).
- A direct HTTP/HTTPS file download action using Android DownloadManager.
- A folder picker that persists the user's selected folder permission.
- A visible status area.

## Build
Open the project in Android Studio, sync Gradle, then select Build > Build APK(s).

## Not yet implemented
The app does **not** yet contain yt-dlp or platform-specific extraction/search adapters, audio/video quality selection, playlists, a persistent in-app queue, or saving downloads into the chosen SAF folder. The folder picker currently remembers the selected folder, while Android DownloadManager saves direct files under `Downloads/KINGS Music`.

## Platform and rights notes
Provider buttons are placeholders. Spotify streams are DRM-protected and are not downloaded. Use platform integrations only where permitted by the service and the content owner. This project is an original scaffold and does not copy YTDLnis branding or source.
