<p align="center">
  <img src="images/icon.png" width="128" height="128" alt="MyMacFriend icon">
</p>

<h1 align="center">MyMacFriend</h1>

<p align="center">
  <b>A lightweight helper to monitor and clean your Mac.</b><br>
  Why is my Mac slow, hot or loud, and where did the disk space go? MyMacFriend lives in your menu bar,<br>
  tells you in plain words and shows what is safe to clear.
</p>

<p align="center">
  <a href="https://github.com/mackanfkp/mymacfriend-releases/releases/latest/download/MyMacFriend.dmg"><b>Download for Mac</b></a>
  ·
  <a href="https://mymacfriend.com">mymacfriend.com</a>
  ·
  <a href="https://mymacfriend.com/guide/">Guide</a>
  ·
  <a href="https://mymacfriend.com/privacy/">Privacy</a>
</p>

<p align="center">
  Free · under 10 MB · Apple silicon and Intel · macOS 15 or later
</p>

<p align="center">
  <img src="images/health.png" width="820" alt="The Health tab explaining why the Mac is slow">
</p>

This repository holds the release builds only. The app's website is [mymacfriend.com](https://mymacfriend.com).

## What it does

| | |
|---|---|
| **Health** | Why is my Mac slow, hot or loud? It explains what stands out in the last minute, in plain words, and names the app behind it. |
| **CPU, memory, network, disk** | What your Mac is doing right now, with live graphs and the processes behind each number. |
| **Rewind** | Why was my Mac slow at 14:32? The whole day on one chart, and any minute in detail. |
| **Space** | Where did my disk space go? Caches, leftovers and trash outside the Trash, each marked safe to clear or check first. |
| **Startup** | What starts by itself, who made it, and what apps you removed left behind. |
| **Usage** | Where did my day go? Time per app, window and website, and projects from git. |
| **What is this?** | A plain explanation of any process: what it is, who made it, and whether it is safe to quit. |
| **Sensors and battery** | Temperatures, fans, power and battery health. |
| **Menu bar** | The essentials at a glance, one click away. |

<table>
  <tr>
    <td width="50%"><img src="images/space.png" alt="Space: caches and leftovers with what is safe to clear"></td>
    <td width="50%"><img src="images/rewind.png" alt="Rewind: the day on one chart"></td>
  </tr>
  <tr>
    <td align="center">Space: what takes room, and what is safe to clear</td>
    <td align="center">Rewind: the whole day on one chart</td>
  </tr>
  <tr>
    <td width="50%"><img src="images/process-details.png" alt="What is this? A process explained"></td>
    <td width="50%"><img src="images/usage.png" alt="Usage: time per app and website"></td>
  </tr>
  <tr>
    <td align="center">What is this? Any process, explained</td>
    <td align="center">Usage: where the day went</td>
  </tr>
  <tr>
    <td width="50%"><img src="images/startup.png" alt="Startup: what starts by itself"></td>
    <td width="50%"><img src="images/sensors.png" alt="Sensors: temperatures, fans and battery"></td>
  </tr>
  <tr>
    <td align="center">Startup: what starts by itself</td>
    <td align="center">Sensors: temperatures, fans and battery</td>
  </tr>
</table>

## Install

### With the disk image (easiest)

1. Download **[MyMacFriend.dmg](https://github.com/mackanfkp/mymacfriend-releases/releases/latest/download/MyMacFriend.dmg)**.
2. Double-click it and drag MyMacFriend onto the Applications folder in the window that opens. Then eject the disk image.
3. Open MyMacFriend from Applications. It is not yet signed with an Apple Developer ID, so the first time macOS says
   it cannot check the app. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
   After that it opens normally, sits in the menu bar and starts a short welcome tour.

<p align="center">
  <img src="images/install-dmg.png" width="560" alt="The disk image window: drag MyMacFriend to Applications">
</p>

### From Terminal

1. Download **[MyMacFriend.zip](https://github.com/mackanfkp/mymacfriend-releases/releases/latest/download/MyMacFriend.zip)** and open it in Downloads.
   It unpacks to a folder named after the version, `MyMacFriend-<version>`, such as `MyMacFriend-1.2.3`.
2. Run its installer, with the version you downloaded (or drag `install.sh` into Terminal):

   ```sh
   bash ~/Downloads/MyMacFriend-<version>/install.sh
   ```

macOS asks once before the first launch, just as with the disk image.

### Check the download (optional)

Each [release](https://github.com/mackanfkp/mymacfriend-releases/releases) shows a SHA-256 checksum for each file,
and so does [mymacfriend.com/download](https://mymacfriend.com/download/). To compare:

```sh
shasum -a 256 ~/Downloads/MyMacFriend.dmg
```

## Use it

- **Click the menu bar icon** for a quick look: what needs attention, live graphs, Keep Awake, and a way into the app.
- **Right-click it** for the full menu.
- **Start with Health** when something feels off. Each finding names the processes behind it and links to the details.
- **Press ⌘K** to search pages, questions and explanations, or click any **?** beside a label to learn what it means.
- **Settings** choose what the menu bar shows, what Usage tracks, and which apps and websites it never tracks.

<p align="center">
  <img src="images/menubar.png" width="320" alt="The menu bar panel">
</p>

## Update or remove

- **Update:** install the new version the same way. Your settings and history are kept.
- **Remove:** run the uninstaller. It keeps your settings and history unless you add `--purge`, which asks first.

  ```sh
  bash /Applications/MyMacFriend.app/Contents/Resources/install.sh uninstall
  ```

## Privacy

Everything MyMacFriend measures is stored on your Mac, and nothing about you is uploaded. It only goes online for the
few things listed on the [privacy page](https://mymacfriend.com/privacy/). Downloads come
from GitHub, which sees the downloader's IP address under its own privacy statement.

## Free and Pro

MyMacFriend is free during the beta, Pro included. Later, a one-time Pro licence unlocks the full history, more
detail and acting for you; the free parts stay free. See [mymacfriend.com/pro](https://mymacfriend.com/pro/).

## Questions

Read the [guide](https://mymacfriend.com/guide/) or write to **hello@mymacfriend.com**. Privacy requests:
**privacy@mymacfriend.com**.

---

<p align="center">Made by <b>Ashokbay IT</b> in Sweden · © 2026</p>
