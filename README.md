# LarpGrep

A personal fork of [Pictogrep](https://github.com/tiagohierath/pictogrep) for collecting and organizing visual references in a local image library.

I brought together features I found useful for my personal day-to-day use and drawing setup. This is an independent, experimental project, not an official Pictogrep release.

## Screenshots

These screenshots use an empty demo library. They contain no personal or adult images, so they show the interface rather than a populated collection.

| Desktop | Android phone |
| --- | --- |
| ![LarpGrep desktop interface](larpgrep-desktop-empty-library.png) | ![LarpGrep mobile interface](larpgrep-mobile-empty-library.png) |

## Features

- Organize local images into a library and folders, with filename and visual search.
- View images with similar references and arrange storyboards.
- Use Pinterest tools and a browser extension to send supported images or pages to the PC app.
- Open the responsive mobile web portal to browse and download library images, upload images, and organize collections from a phone.

## Downloads

Get the preview files from [LarpGrep Releases](https://github.com/dopaminex2/LarpGrep/releases). The first preview includes Linux x86-64, the browser extension, and a source snapshot. **There is no Android APK or Windows installer yet.** On Android, the current client is the web portal in the browser.

## Install on Linux

1. Download `larpgrep-linux-amd64.tar.gz` and `larpgrep-linux-amd64.tar.gz.sha256` from the release.
2. In your downloads folder, verify the checksum:

   ```bash
   sha256sum -c larpgrep-linux-amd64.tar.gz.sha256
   ```

3. Extract the app to a permanent folder and create desktop shortcuts:

   ```bash
   mkdir -p "$HOME/.local/opt/larpgrep"
   tar -xzf larpgrep-linux-amd64.tar.gz -C "$HOME/.local/opt/larpgrep"
   "$HOME/.local/opt/larpgrep/larpgrep-linux-amd64" install-desktop
   ```

4. Open **LarpGrep** from your applications menu. The first launch may download the visual search model; filename search works without it.

This archive is for 64-bit Linux on most Intel and AMD PCs. Keep the executable in the permanent folder because the shortcuts point to it.

## Install the browser extension

1. Download and extract `LarpGrep-browser-extension-0.2.1.zip` to a permanent folder.
2. Open `chrome://extensions`, `brave://extensions`, `edge://extensions`, or `vivaldi://extensions`.
3. Turn on **Developer mode**, choose **Load unpacked**, and select the extracted extension folder.
4. Keep LarpGrep running on the PC. Right-click a supported image or page and choose **Send to LarpGrep**.

## Use on Android

The Poco X7 Pro can use the web portal without an APK. The portal still needs HTTPS with a certificate trusted by Android for the PC address. The QR code cannot install or approve certificates. Do not forward the portal port on your router.

1. Connect the phone and PC to the same Wi-Fi network.
2. Configure HTTPS on the PC using [`docs/mobile-portal.md`](docs/mobile-portal.md). The certificate must match the address and be trusted by Android.
3. In the PC app, open **Open library on phone** and choose **Generate QR**.
4. Scan the QR with the phone camera and open the address in the browser. The QR can be used once and expires after three minutes.

The portal lets you browse and download images, create or rename collections, and upload multiple images from the phone. **End access** on the PC revokes the session.

## The app, extension, and mobile client

The Go app on the PC manages the library, downloads, folders, search, and storyboards. The browser extension adds right-click actions for sending images and supported pages to the local app. The phone portal is a web interface paired by QR; it is not an installed Android app.

## Build from source

Requires Go 1.25 or newer:

```bash
go build -o larpgrep .
./larpgrep web
```

The Pinterest import engine may also need Python 3.10 or newer and `curl_cffi`:

```bash
python3 -m venv .venv
.venv/bin/pip install 'curl_cffi>=0.11'
```

## Credits and license

This project is derived from Pictogrep. Keep the original copyright notices and MIT license in [`LICENSE`](LICENSE). Changes in this fork are for personal use and may change.
