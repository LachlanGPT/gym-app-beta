# Privacy and backups

Gym App works offline. It has no account system, internet permission, advertising or analytics. It stores your routines, exercise notes, workouts, bodyweight entries and preferences on your device. Android may include app data in system backups, depending on your phone settings.

## What can leave your phone?

- **Exports** go to the location you choose in Android’s file picker. If you choose a cloud provider, that service handles the file.
- **Version details** go to your clipboard only when you tap Copy version details. They contain the app version and Android API level.
- **Feedback** is optional. GitHub shows your account name with your report. Reports can become public, including ones written during private testing. Use made-up examples.
- **Rest alerts** can include the exercise name and set number. Android’s notification and lock-screen settings control where these appear.

## Keep a copy of your history

In **Settings**, tap **Export to a file** and choose a private location. Wait for the message starting with **Saved**. Keep a separate copy before changing phones, updating or removing the app.

The export is a readable JSON file. It can include notes, bodyweight and unfinished workouts. It is not password-protected. Never attach it to a GitHub issue.

**Import replaces the records in the app you have open.** It does not merge two histories.

1. Export what is on the destination phone first. Keep that file separate from the one you plan to import.
2. Choose **Settings → Import from a file** and select the backup. Check the workout count and dates in the summary.
3. Tap **Replace** only if you recognise the backup. Otherwise, tap **Cancel**.

The file size limit is 10 MiB for both export and import. Preferences such as your theme stay on the device.

## Removing data

You can delete individual workouts from History and weigh-ins from Bodyweight. Clearing app storage or uninstalling can remove local records. Copies you exported, shared or backed up through another service remain there until you remove them separately.

[Return to Gym App](README.md)
