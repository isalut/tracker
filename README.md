# Mission Control 2.0

A mobile-first, offline daily routine, AFSB preparation, government-exam and performance tracker built with HTML/CSS/JavaScript and Capacitor 6.

## What's new in 2.0

- Complete minimal visual redesign with cleaner typography, spacing, cards, controls and responsive layouts.
- Light and dark themes with a theme switch in the header. The selected appearance is saved locally.
- Improved mobile touch targets, form layout, navigation, task cards and modal presentation.
- Accessibility improvements: browser zoom is no longer disabled, focus states are visible, and reduced-motion preferences are respected.
- Local date handling avoids UTC date rollovers in date navigation and daily keys.
- Existing tracker data and feature identifiers are retained.

## Existing features retained

- Daily 4 AM–10 PM routine with four shifts.
- Add, edit, delete, complete and reorder tasks.
- Everyday task templates and Today Only tasks.
- Weekend Heavy-Lift Mode.
- AFSB physical metrics: running, push-ups, strength sets, interview drills and psych sets.
- Government exam mock-test log, score summaries, weak areas and remarks.
- Interview / PIQ notes and personal-project notes.
- Government-exam syllabus progress tracking.
- WAT, SRT, interview, lecturette, TAT and 50-minute study timer presets.
- End-of-day report, discipline rating and debrief.
- Monthly performance report, consistency heatmap and text dossier export.
- Offline JSON backup and restore.
- Data remains in the browser's local storage; no account or server is required.

## Build an Android APK with GitHub Actions

This repository is configured to build a debug APK in GitHub Actions. The Android project is generated during the workflow, so you do not need to commit an `android/` directory.

1. Create a new GitHub repository.
2. Extract this ZIP and upload **all** its contents, including the hidden `.github` folder and its workflow file.
3. Commit the files to the `main` or `master` branch.
4. In GitHub, open **Actions**.
5. Select **Build Android Debug APK** and choose **Run workflow** (or push a commit to trigger it).
6. When the workflow completes, open the run and download the `Mission-Control-APK` artifact.
7. Extract the artifact ZIP to get `app-debug.apk`.
8. Transfer the APK to an Android phone and install it. Android may ask you to allow installation from that file source.

## Local web preview

Open `www/index.html` in a modern browser. For an Android build, use the GitHub Actions workflow above.

## App details

- App ID: `com.missioncontrol.tracker`
- App name: `Mission Control`
- Capacitor: 6
- Web directory: `www`
- Storage: browser local storage (offline)

## Important data note

Tracker data is stored locally on the device/browser. Export a JSON backup before clearing app data, uninstalling the app, or moving to another device. Restoring a backup replaces the current tracker state.
