# Murmur releases

Android builds of **Murmur**, a phone app for talking to Claude through a Hollyland LARK A2 wireless mic.
This repo only hosts the releases; the source code is kept elsewhere.

## Install

On your Android phone (Android 13 or later), open:

**https://github.com/exbinsorcer/murmur-releases/releases/latest/download/murmur.apk**

Then open the downloaded `murmur.apk` and tap **Install**. If Android asks, allow your browser or Files app to install apps.

## Updates

You only install once. When a new version is published, Murmur shows **Update available**: tap it, and the first time
allow Murmur to install its updates. You can also check from **Device › App updates**.

Each release has two files:

- `murmur.apk`: the app, signed with Murmur's release key. Android only accepts updates signed with that same key.
- `update.json`: what the app reads to find the newest version (version, download link, SHA-256 checksum, size, notes).
  The app checks the downloaded APK against this checksum before installing it.
