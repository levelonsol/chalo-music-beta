# Set up Chalo Music Beta

## 1. Install

1. On Android, open the [official download page](https://github.com/levelonsol/chalo-music-beta/releases/latest).
2. Under Assets, download **chalo-music.apk**. Do not choose a source-code archive.
3. Open the APK. If Android asks, allow installation from the browser or Files app you are using. This beta does not request permission to install other apps.
4. Open **Chalo Music Beta**. No GitHub account or token is needed.

Download from the official repository only. Android developer verification rules and device policies may affect sideloading. Do not disable device protection or reset a device to install this beta. If installation is blocked, report the message with your Android version.

## 2. Prepare one folder

Keep originals in a permanent folder, for example:

```text
Music/VenueMusic/
  morning.m3u8
  lunch.m3u8
  Tracks/
    morning-song.mp3
    lunch-song.mp3
```

A playlist is a text list of file paths, not the audio itself. For example, `lunch.m3u8` can contain:

```text
#EXTM3U
#PLAYLIST:Lunch
Tracks/lunch-song.mp3
```

Use `.m3u8` for UTF-8 filenames. Relative paths are resolved from the playlist's location. Select the parent folder containing both playlists and Tracks, not only a playlist file. Keep the selected folder and its files in place after import.

## 3. Link the folder

1. Open **Playlists**. Create a playlist if needed to reveal **Import music folder**.
2. Choose **Import music folder**, navigate to **VenueMusic**, and choose **Use this folder**. Grant access when Android asks.
3. Wait until indexing finishes. Songs are indexed before playlist paths are matched.
4. Check the library count and each imported playlist. Report unresolved entries before using the schedule.

Folder import stores file references, metadata and artwork. It does not create another copy of your audio. Re-importing the same folder matches existing tracks rather than adding duplicates. Existing legacy private copies are removed individually only after their original files are verified and linked; an unreadable original retains its previous copy. Covers and metadata still use some private app storage.

Importing playlists does **not** automatically import a schedule from an arbitrary `schedule.json`. Configure it in Schedule as described below.

## 4. Set the schedule

1. Set the venue's **Time zone** in Settings.
2. In **Schedule → Add time slot**, choose a playlist, start/end times, shuffle/repeat options, and enable the slot.
3. Repeat for the day. Gaps mean silence. Avoid overlapping slots.
4. Enable **Automatic scheduled playback** in Settings.
5. If testing with **Play now**, choose **Return to schedule** afterwards. Play now is a manual override.

A fresh beta starts with an empty library and schedule. No Chalo venue playlists or schedules are included.

## 5. Background and optional boot startup

**Play in the background** keeps the native playback service running when leaving the screen. A media notification provides normal playback controls. If needed, allow unrestricted battery/background activity in the device's own settings. Some manufacturers also have an Autostart setting.

**Start on device boot** is optional and off by default. When enabled, Chalo evaluates the saved schedule at boot, clears the saved operator pause once, and resumes the applicable queue. Normal schedule rules still apply: outside enabled time slots there is no playback. Existing queue/date and completed-playlist rules remain in effect.

On Android 15+ the app may ask for **Display over other apps** to open once after boot and start playback. It does not draw a floating player, replace Home, lock navigation or repeatedly return to the foreground. Without the permission, startup stays off on devices that require it. Device/OEM restrictions can still block startup.

Allow exact alarms if the settings screen requests it for schedule boundaries. The app uses a foreground media service and media notification. Android Force stop deliberately stops playback; open the app again afterwards.

## 6. Acceptance check on your own device

Before using it at a venue:

- Play a track and verify audio, not just an animation.
- Switch to your POS or another app for several minutes. Verify music continues.
- Lock the screen and verify music continues.
- Set two short, non-overlapping test slots and verify the actual transition; restore your real schedule afterwards.
- During scheduled hours, pause, then reboot a spare device. Verify music starts without pressing Play. A locked device may need unlocking before storage is available.
- Seek and skip tracks, then close/reopen the player and verify saved progress.

Never reboot a live POS during sales to run these tests. Boot behaviour has not been validated across all devices. Keep a fallback music option while testing.

## 7. Updates: announcements, then download

Chalo checks the public beta feed on open/resume and periodically while open, at most once every six hours. **Check for updates** checks immediately and shows the result. It does not download an APK, install it, or close your player.

When a version is available, choose **Download page**, download **chalo-music.apk**, and open it with Android's installer. Choose **Update**, not uninstall. Open the beta again if needed after installation. The same beta package/signing identity preserves its library and schedule. Installation briefly stops playback. No reboot is required.

No notification push service or guaranteed background checking while the app is stopped is included. GitHub outages or API limits may delay checks; retry later or open the official download page directly.

## 8. Backups and changing music

Use **Settings → Export configuration** before changing the library. This saves playlists, schedule and settings, not audio. Keep a separate backup of your original music folder.

For new music, add files and update relative playlist paths, then import the parent folder again. Verify playback before deleting old originals. Files still referenced by playlists or saved queues must remain available. Importing an empty or changed playlist can change its contents, so keep your backup.

If you see a reference error, verify the file exists, select the parent folder again and wait for import to finish. Do not uninstall, clear app data or copy the entire library again as a repair step.
