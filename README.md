# Download DULJA (دلجة)

**Talk to your computer and it does the work.** DULJA opens apps, folders and websites, clicks and types for you, and writes Word, Excel and PowerPoint files.

DULJA is an AI voice agent for Windows, Mac and Linux (Mac and Linux are beta), in English and Arabic. See what it can do at **[dulja.aldailami.com](https://dulja.aldailami.com/)** ([بالعربية](https://dulja.aldailami.com/ar/)).

Pick your computer and click to download. These links always give you the newest version.

| Your computer | Download |
|---|---|
| **Windows** (10 and 11) | ⬇️ **[Download DULJA for Windows](https://github.com/edres101/DULJA-releases/releases/latest/download/dulja-windows-x64.exe)** |
| **Mac with Apple chip** (M1, M2, M3, M4 and newer) | ⬇️ **[Download DULJA for Mac (Apple chip)](https://github.com/edres101/DULJA-releases/releases/latest/download/dulja-macos-arm64)** |
| **Linux** (64-bit: Ubuntu 24.04+, Debian 13+, Fedora 40+) | ⬇️ **[Download DULJA for Linux](https://github.com/edres101/DULJA-releases/releases/latest/download/dulja-linux-x64)** |

DULJA for Mac needs a Mac with an Apple chip (M1 or newer). To check, click the Apple menu  → **About This Mac**: it should say **Chip: Apple M…**.

## Opening DULJA the first time

### Windows

1. Double-click **dulja-windows-x64.exe** in your Downloads folder.
2. If a blue box says **"Windows protected your PC"**, click **More info**.
3. Click **Run anyway**. Windows only asks this the first time.
4. DULJA installs itself and opens. From now on, find **DULJA** in the Start menu or Windows search, or use the desktop shortcut. You can delete the downloaded file. To uninstall, go to **Settings → Apps → Installed apps → DULJA**.

### Mac

1. In your Downloads folder, **right-click** (or Control-click) the DULJA file and choose **Open**, then click **Open** again. You only need to do this the first time. On newer macOS, if it says Apple **could not verify** DULJA, go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
2. Open **System Settings → Privacy & Security** and allow DULJA under **Screen Recording**, **Accessibility** and **Microphone**. DULJA needs these to see the screen, click for you and hear you.
3. If macOS says the file **can't be opened because it isn't executable** (or nothing happens), open the **Terminal** app, paste this line and press Return, then try step 1 again:
   ```
   chmod +x ~/Downloads/dulja-macos-arm64
   ```
   This just marks the file as an app you're allowed to run.

### Linux

1. Open a terminal in the folder where you downloaded DULJA.
2. Make it runnable: `chmod +x dulja-linux-x64`
3. Run it: `./dulja-linux-x64`

## Updates

You never need to come back here. DULJA checks for new versions by itself. When one is ready, the bottom of DULJA's panel shows an **Update** button: press it, then press **Update now**. DULJA downloads the new version, checks it is intact, and restarts.

**Already using Glide?** DULJA is the new name of Glide. Update from inside Glide as usual, or download DULJA above. Your settings and sign-ins are kept.

## All versions

Every version, with release notes and the `.sha256` fingerprint files, is on the [Releases page](https://github.com/edres101/DULJA-releases/releases).
