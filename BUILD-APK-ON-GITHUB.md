# Build an APK with GitHub Actions (no laptop)

1. Create a new GitHub repository named `kings-music-assist`.
2. Upload the contents of this project into the repository, keeping the folder structure (including `.github/workflows/android-apk.yml`).
3. Open the repository's **Actions** tab.
4. Select **Build KINGS Music Assist APK**.
5. Tap **Run workflow** (or wait for the first push build to finish).
6. Open the completed workflow run, scroll to **Artifacts**, and download `KINGS-Music-Assist-debug-APK`.
7. Extract the downloaded artifact ZIP; it contains `app-debug.apk`. Open it on your phone to install.

If GitHub asks, enable Actions for the repository. The artifact is a debug APK, not a Play Store release.

Note: This compiles the current starter app. It does not magically add the unfinished platform extractors/search integrations.
