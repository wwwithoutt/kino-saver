# Kino Saver — Privacy Policy

## What is stored
For each video you watch, Kino Saver stores the playback position, video duration, season and episode numbers (if detected), the page title, the page address, and the time of the last update. If sync is used, the server also keeps a list of your connected devices (browser and system name, such as "Chrome · Mac", and when the extension window was last opened). Kino Saver does not run on YouTube and YouTube Music.

For series, Kino Saver also keeps a list with the series name, page address, status, the numbers of the episodes you finished and the last episode position. The list is kept in your browser. When sync is on, the extension also sends it to the sync server, but the current version of the server does not store it. You can turn the list off in Settings.

## Where it is stored
In your browser's local extension storage. Sync turns on when you open the extension window for the first time: Kino Saver then creates a random sync code. From that moment the progress data, including page titles and addresses, is also sent over HTTPS to the Kino Saver sync server (Cloudflare Workers) and linked only to that code. The server stores a hash of the sync code, not the code itself. When you connect a new device, the sync code is kept on the server for up to 10 minutes, encrypted with the one-time 6-digit code, and erased as soon as the new device receives it. No accounts, names, emails or other personal data are collected.

## How it is used
Only to offer resuming a video and to sync your progress between your own devices. Data is not sold, shared with third parties, or used for advertising or any other purpose.

## Deleting data
You can remove single videos or clear the whole history in the extension window; removals are synced to the server and your other devices. History is deleted automatically 10 days after the last update. The series list has no time limit: a series stays in your browser until you remove it in the Series tab or remove the extension. Removing the extension deletes all local data. To stop syncing a device, use "Disconnect this device" in the extension window.
