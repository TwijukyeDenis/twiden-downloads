# Twiden

Twiden reads, edits, converts, files and summarises your documents, and helps you study them. It works on your own phone or
computer, without an account. Your documents stay there. It is free.

This page has the installers. The newest version is under **[Releases](https://github.com/TwijukyeDenis/twiden-downloads/releases/latest)**.

## Which file do I need?

| You have | File |
|---|---|
| Most Android phones | `Twiden-<version>-arm64-v8a.apk` |
| An older Android phone (Android 7 or newer), when the first file does not install | `Twiden-<version>-armeabi-v7a.apk` |
| A computer with 64-bit Windows 10 or 11 | `Twiden-Setup-<version>.exe` |
| The same, without installing | `Twiden-<version>-portable.zip` |

The file for `x86_64` is for Android on some Chromebooks and in emulators.

## Installing

**Android.** Open the downloaded file. Android may ask you to allow your browser to install apps.
If you already have Twiden, install over it: your documents stay.

**Windows.** Open the setup. Windows may say "Windows protected your PC", because Twiden has no paid certificate:
choose *More info*, then *Run anyway*. No administrator password is needed.

## New versions

From version 2.2.0, Twiden looks here once a day for a new version, tells you, and downloads and installs it when you choose
that. It sends nothing about you or your documents. You can turn it off in Settings, Updates.

`latest.json` is the file that Twiden reads. It is signed, so Twiden only accepts versions from its maker, and it holds the
SHA-256 of every file.
