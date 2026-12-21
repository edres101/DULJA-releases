# Download Glide

**Talk to your computer and it does the work.** Glide opens apps, folders and websites, clicks and types for you, and writes Word, Excel and PowerPoint files.

Pick your computer and click to download. These links always give you the newest version.

| Your computer | Download |
|---|---|
| **Windows** (10 and 11) | ⬇️ **[Download Glide for Windows](https://github.com/edres101/glide-releases/releases/latest/download/glide-windows-x64.exe)** |
| **Mac with Apple chip** (M1, M2, M3, M4 and newer) | ⬇️ **[Download Glide for Mac (Apple chip)](https://github.com/edres101/glide-releases/releases/latest/download/glide-macos-arm64)** |
| **Mac with Intel chip** (older Macs) | ⬇️ **[Download Glide for Mac (Intel)](https://github.com/edres101/glide-releases/releases/latest/download/glide-macos-x64)** |
| **Linux** (64-bit: Ubuntu 24.04+, Debian 13+, Fedora 40+) | ⬇️ **[Download Glide for Linux](https://github.com/edres101/glide-releases/releases/latest/download/glide-linux-x64)** |

Not sure which Mac you have? Click the Apple menu  → **About This Mac**. If it says **Chip: Apple M…**, use *Apple chip*. If it says **Processor: Intel**, use *Intel*.

## Opening Glide the first time

### Windows

1. Double-click **glide-windows-x64.exe** in your Downloads folder.
2. If a blue box says **"Windows protected your PC"**, click **More info**.
3. Click **Run anyway**. Windows only asks this the first time.

### Mac

1. In your Downloads folder, **right-click** (or Control-click) the Glide file and choose **Open**, then click **Open** again. You only need to do this the first time. On newer macOS, if it says Apple **could not verify** Glide, go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
2. Open **System Settings → Privacy & Security** and allow Glide under **Screen Recording**, **Accessibility** and **Microphone**. Glide needs these to see the screen, click for you and hear you.
3. If macOS says the file **can't be opened because it isn't executable** (or nothing happens), open the **Terminal** app, paste this line and press Return, then try step 1 again:
   ```
   chmod +x ~/Downloads/glide-macos-*
   ```
   This just marks the file as an app you're allowed to run.

### Linux

1. Open a terminal in the folder where you downloaded Glide.
2. Make it runnable: `chmod +x glide-linux-x64`
3. Run it: `./glide-linux-x64`

## Updates

You never need to come back here. Glide checks for new versions by itself. When one is ready, the ⚙ button shows a green dot: open **Settings → Updates** and press **Update now**. Glide downloads the new version, checks it is intact, and restarts.

## All versions

Every version, with release notes and the `.sha256` fingerprint files, is on the [Releases page](https://github.com/edres101/glide-releases/releases).
