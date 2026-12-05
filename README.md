# <img width="32" height="32" alt="icon-32" src="https://github.com/user-attachments/assets/1ace2f7c-3cab-4bed-af7d-2d6339e086c6" /> WiFi File Sender

[Polski](README.pl.md)

A simple Android app for quickly transferring (also managing and previewing) files and folders between a phone and a computer over WiFi using a web browser, with a convenient and functional interface.

<img width="155" height="344" alt="Screenshot App" src="https://github.com/user-attachments/assets/56aeeb0c-6fe8-4373-a44e-de2e9695d0f0" /> &nbsp; <img width="660" height="345" alt="Screenshot app Interface 1" src="https://github.com/user-attachments/assets/525fee7e-7c0e-47ea-ad0e-9cbd7ff95146" />

## What it is
WiFi File Sender turns your phone into a small file server on your local network. You start it in the app, open the address shown on the screen in any web browser on your computer (or another device), and manage the phone's files right from the browser. No need for a cable, software on the computer, cloud and account.

## Features
- Browse internal storage and the memory card, with list and grid views, sorting, search, file type filters and bookmarks
- Preview images, video, audio and text files, with a full-screen viewer and thumbnails
- Upload files and whole folders (drag & drop), download files and folders (folders are packed into a ZIP on the fly), with progress and cancel
- Move, rename, delete and create folders, including moving between internal storage and the memory card, with duplicate handling (replace, rename, merge)
- Browse ZIP archives like regular folders
- History of transfers
- Dark and light theme, English and Polish language
- Home screen widget, status notification and hotspot support
- Works entirely on your local network with the minimum number of required permissions
- Completely free, with no ads or artificial limits on speed or features

#### Requirements
- Android 7.0 (API 24) or newer
- The phone and the computer on the same WiFi network (or the computer connected to the phone's hotspot)
- A modern web browser on the computer

## Installation
1. Download the latest APK [WiFi-File-Sender.apk](https://github.com/xeophyte/WiFi-File-Sender/releases/latest/download/WiFi-File-Sender.apk), [see release notes
](https://github.com/xeophyte/WiFi-File-Sender/releases/latest).
2. Open it on the phone and allow installation from this source when asked. Android or Google Play Protect may show a warning because the app is not installed from Google Play.
3. On first launch grant the requested permissions.

## Usage
1. Connect the phone to WiFi (the same network as the computer) or turn on its hotspot.
2. Open the app and tap **Start server**.
3. The app shows an address like `http://192.168.1.20:8080`. Enter it in the browser on the computer.
4. To stop the server, tap **Stop server** (or use the widget). The default port 8080 can be changed in the app settings.

#### Privacy and security
The app collects no personal data and sends nothing over the internet. See [PRIVACY.md](PRIVACY.md).

#### Feedback
Found a bug or have a suggestion? Please open an [issue](../../issues).

#### License
The app is provided free of charge. The source code is not publicly available. See [LICENSE](LICENSE) for details.
