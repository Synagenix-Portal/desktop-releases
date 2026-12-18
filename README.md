# Synagenix Desktop

[Choose a download](https://www.synagenix.com/desktop) for your computer and check the version and file size before installing. The [releases](https://github.com/Synagenix-Portal/desktop-releases/releases) here contain the official installers and their SHA-256 checksums.

## Install on Mac

Download `Synagenix-1.0.0-mac-universal.dmg` on macOS 13 or later. The same installer works on Apple silicon and Intel Macs. It is signed with Developer ID and notarized by Apple. Open the disk image, drag Synagenix to Applications, then launch it from Applications.

To check the download in Terminal, run `shasum -a 256` followed by the path to the disk image. Compare the result with the SHA-256 on the download page.

## Install on Linux

Run `uname -m` if you need to check the processor. Open the matching package in your system's software installer.

| System | Intel or AMD, 64-bit | ARM, 64-bit |
| --- | --- | --- |
| Ubuntu and Debian | `amd64.deb` | `arm64.deb` |
| Fedora | `x86_64.rpm` | `aarch64.rpm` |

For a download check, run `sha256sum` followed by the file name. Compare the result with the value shown on the [download page](https://www.synagenix.com/desktop). Discard the file if they differ.

## Sign in and get alerts

Open Synagenix and sign in with your portal account. The app requires an internet connection. You can turn on **Desktop alerts** from the notification bell and choose **Send test alert**. Keep the app open or minimized to receive alerts.

The portal updates automatically. Use **Check for Updates** in the app to check for a new desktop version. Visit the [portal](https://www.synagenix.com/auth) for account help. Keep personal information and records out of public posts.
