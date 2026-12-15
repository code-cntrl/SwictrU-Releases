# SwictrU

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="android/switchru/branding/SwictrU-banner.png">
    <img src="android/switchru/branding/SwictrU-swap.gif" alt="SwictrU Spotlight banner" width="320">
  </picture>
</p>

<p align="center">
  <strong>Your recent TV apps, one button away.</strong><br>
  <a href="#installing-swictru">Install</a> &middot; <a href="#features">Features</a> &middot; <a href="#set-up-a-remote-shortcut">Remote shortcuts</a> &middot; <a href="#permissions-and-privacy">Permissions &amp; privacy</a>
</p>

**Switch seamlessly to any of your recent apps, not just the last one.** After Google [removed Android TV's original Recent Apps switcher](https://android.googlesource.com/platform/frameworks/base/+/0e88d32b96526adc241ce7a0970e8177b4254810), we built SwictrU to do that one thing beautifully. With the overlay enabled, your remote shortcut brings up a slim row of tiles right over the app you're using, leaving the rest of the picture clear. Tap **OK** to jump back, or browse **Left** and **Right** to pick another app. No detour through Home.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="android/switchru/media/recent-apps.png">
    <img src="android/switchru/media/recent-apps.gif" alt="SwictrU moves the white focus ring between recent apps as you browse left and right" width="920">
  </picture>
</p>

## Installing SwictrU

SwictrU works alongside your launcher on Android TV and Google TV, including Google TV Streamer. Your app history stays on your TV.

**On your TV:** Open [Downloader by AFTVnews](https://www.aftvnews.com/downloader/), enter **1111756** in the URL field, then choose **Go** and **Install**.

**From a phone or computer:** [Download SwictrU.apk](https://github.com/code-cntrl/SwictrU-Releases/releases/latest/download/SwictrU.apk). Transfer it to the TV and open it with a file manager, or [install with ADB](android/switchru/README.md#install-with-adb).

Both options get the latest signed APK without a GitHub account.

1. **Enable Usage access.** Open SwictrU, choose **Open usage access**, turn on **SwictrU** and press **Back**. If the strip is empty, open another app and return to SwictrU.
2. **Add a shortcut (optional).** [Map a long press of OK or use the star button](#set-up-a-remote-shortcut) to open SwictrU without going through Home.

## Features

### Recent apps

Browse up to **12 apps** from the past week, including sideloaded apps. The strip fades after **10 seconds** of inactivity.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="android/switchru/media/recent-apps.png">
    <img src="android/switchru/media/recent-apps.gif" alt="Browsing recent apps with the D-pad" width="720">
  </picture>
</p>

### Quick Swap

Open SwictrU over an app and tap **OK** to switch to the previous one. Repeat to switch back.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="android/switchru/media/quick-swap.png">
    <img src="android/switchru/media/quick-swap.gif" alt="Quick Swap switches from the photo gallery to the music player and back" width="720">
  </picture>
</p>

<details>
<summary>How SwictrU picks and highlights apps</summary>

The strip shows usage history, not running processes. It skips Home, Settings, SwictrU and stopped apps. Relaunching a stopped app brings it back.

Apps stay in newest-first order. If the first tile is the current app and there's another tile, Quick Swap highlights the second one. Otherwise, the first tile gets focus. Reopening the strip while it's visible keeps your selection.

</details>

### App settings

Press **D-pad Up** for Android's **App info**. Choose **Force stop** there and confirm if available.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="android/switchru/media/app-info.png">
    <img src="android/switchru/media/app-info.gif" alt="Pressing Up on the Live TV tile opens its Android App info panel" width="720">
  </picture>
</p>

### Live Play

Press **D-pad Down** to enable cover art and the **Playing** badge. A [direct overlay shortcut](android/switchru/README.md#direct-overlay) helps keep video playing while you browse, though some players may pause.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="android/switchru/media/live-play.png">
    <img src="android/switchru/media/live-play.gif" alt="The music tile updates its cover art as tracks change and hides the Playing badge when paused" width="720">
  </picture>
</p>

## Set up a remote shortcut

**Google TV Streamer:** [Use the star button](android/switchru/README.md#remote-shortcuts) without installing a mapper.

**Long-press OK or a spare button:** Use [Button Mapper](https://play.google.com/store/apps/details?id=flar2.homebutton), [tvQuickActions](https://play.google.com/store/apps/details?id=dev.vodik7.tvquickactions) or another remote mapper.

1. Install the mapper on your TV. If prompted, enable the mapper's accessibility service in TV settings. SwictrU itself doesn't need this permission.
2. Select **Center/OK** or a spare remote button. Choose **Long press** and leave **Single tap** and **Double tap** at **Default**.
3. Choose **Open an app** and select **SwictrU**. Don't choose the mapper's own **Recent apps** action; it opens a different switcher.

To swap apps, hold <kbd>OK</kbd>, release, then tap it once. If normal OK presses stop working, disable customization for that button and use a spare one instead.

## Remote controls

| Button | What it does |
| --- | --- |
| **Left / Right** | Browse recent apps. The selected tile lifts and gets a white ring. |
| **OK** | Open the selected app. |
| **Back** | Close the strip without switching apps. |
| **Up** | Open Android's **App info** for the selected app. |
| **Down** | Open setup for optional now-playing artwork. |

## Permissions and privacy

| Android permission | Status | Why SwictrU needs it |
| --- | --- | --- |
| **Usage access** | **Required** | Finds recently used apps, sorts them by last use and picks the previous app for Quick Swap. |
| **Display over other apps** | Optional | Shows the strip over your current app. Without it, SwictrU opens as a regular app. |
| **Notification access** | Optional | Lets SwictrU check Android media sessions for the **Playing** badge and cover art. Without it, you see standard app tiles. |

The optional permissions work independently. [Turn access on or off on your TV](android/switchru/README.md#tv-setup).

| Privacy | How SwictrU handles it |
| --- | --- |
| App history | Reads the past seven days from Android on demand. It doesn't save a copy. |
| Screen content | Draws the strip without taking screenshots or recording video. |
| Notifications and media | Checks playback only while the strip is visible. It doesn't read notification text or save media details or artwork. |
| Internet access | SwictrU doesn't request internet access. Your data stays on the TV. |

SwictrU doesn't need root or accessibility access. A separate button mapper may request its own accessibility permission.
