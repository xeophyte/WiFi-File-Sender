# Privacy Policy

**English** | [Polish](PRIVACY.pl.md)

Last updated: 6 December 2026

This policy applies to the Android app **WiFi File Sender** (application ID `xeo.app.wififilesender`).

## Summary
The app does not collect, store on any server, share or sell personal data. It contains no advertising, analytics, tracking or crash-reporting services and requires no account. It does not connect to the internet in any way.

## How the app works
While the server is running, the app listens on a port of your phone (8080 by default) in your local network. A web browser on a device in the same network can then browse and transfer the phone's files. Files are sent directly between the phone and that browser. Nothing passes through any server operated by the author or by anyone else.

## Data stored on your phone
The app keeps the following only in its private storage on the phone (not available to other apps, removed when you uninstall the app): app and interface settings (language, theme, view and sorting per folder, the chosen port and similar), your bookmarks, a history of recent transfers and operations (names and locations of files and folders). This data is not sent anywhere. Automatic backup of the app's data (for example to your Google account) is turned off.

## Permissions
The app uses the minimum number of permissions needed:
- **All files access:** to browse and manage files on the phone and the memory card at your request.
- **Notifications and foreground service:** to keep the server running in the background and show its status.
- **Memory card:** on Android 10 and older if the phone has a memory card, to select the folder to write (entire card possible).
- **Network access (granted automatically):** only to run the server in your local network.

## Security note
The server uses plain HTTP and has no password. While it is running, anyone who can reach your phone in the same network can access its files. Use the app only on networks you trust (for example your home WiFi or your own hotspot) and stop the server when you do not need it.

## Third parties and children
The app uses no third-party services. It is not directed at children and collects no data about anyone.

## Changes and contact
If this policy changes, the new version will be published in this repository with a new date. Questions: please open an [issue](../../issues).
