# <img width="32" height="32" alt="icon-32" src="https://github.com/user-attachments/assets/1ace2f7c-3cab-4bed-af7d-2d6339e086c6" /> WiFi File Sender

**English** | [Polish](README.pl.md)

A simple Android app to quickly manage, preview and transfer files and folders over WiFi using a web browser, with a convenient and functional interface.

<img width="150" height="333" alt="Screenshot App" src="https://github.com/user-attachments/assets/6034f39c-5bf9-4365-9d06-092b28ca94fe" /> &nbsp;&nbsp; <img width="670" height="350" alt="Screenshot app Interface 1" src="https://github.com/user-attachments/assets/835eb3a1-ae4c-4e97-9825-3044d5285c0e" />

## What it is
WiFi File Sender turns your phone into a small file server on your local network. You start it in the app, open the address shown on the screen in any web browser on your computer (or another device), and manage the phone's files right from the browser. No cables, no software on the computer, no cloud and no account.

## Features
- Browse internal storage and the memory card, with list and grid views, sorting, search, file type filters and bookmarks
- Preview images, video, audio and text files, with a full-screen viewer and thumbnails
- Upload files and whole folders (drag & drop), download files and folders (folders are packed into a ZIP on the fly), with progress and cancel
- Move, rename, delete and create folders, including moving between internal storage and the memory card, with duplicate handling (replace, rename, merge)
- Browse ZIP archives like regular folders
- History of transfers
- Dark and light theme, English and Polish interface
- Home screen widget, status notification and hotspot support
- Works entirely on your local network: no internet connection, no account, no data sent anywhere

## Requirements
- Android 7.0 (API 24) or newer
- The phone and the computer on the same WiFi network (or the computer connected to the phone's hotspot)
- A modern web browser on the computer

## Installation
1. Download the latest APK from the [Releases](../../releases/latest) page.
2. Open it on the phone and allow installation from this source when asked. Android or Google Play Protect may show a warning because the app is not installed from Google Play.
3. On first launch grant the requested permissions (see below).

## Usage
1. Connect the phone to WiFi (the same network as the computer) or turn on its hotspot.
2. Open the app and tap **Start server**.
3. The app shows an address like `http://192.168.1.20:8080`. Enter it in the browser on the computer.
4. To stop the server, tap **Stop server** (or use the widget). The default port 8080 can be changed in the app settings.

#### Permissions
- **All files access:** needed to browse and manage the files on the phone.
- **Notifications and foreground service:** keep the server running in the background and show its status.
- **Memory card:** on Android 10 and older, if the phone has a memory card you need to select the folder to write (the entire card is possible).

#### Security notice
The server uses plain HTTP and has no password. While it is running, **anyone on the same network can access the phone's files**. Use it only on networks you trust (for example your home WiFi or your own hotspot) and stop the server when you do not need it.

#### Privacy
The app collects no personal data and sends nothing over the internet. See [PRIVACY.md](PRIVACY.md).

#### Feedback
Found a bug or have a suggestion? Please open an [issue](../../issues).

#### License
The app is provided free of charge. The source code is not publicly available. See [LICENSE](LICENSE) for details.
