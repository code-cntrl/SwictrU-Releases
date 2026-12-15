# SwictrU

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="android/switchru/branding/SwictrU-banner.png">
    <img src="android/switchru/branding/SwictrU-swap.gif" alt="SwictrU Spotlight banner" width="320">
  </picture>
</p>

<p align="center">
  <strong>Your recent TV apps, one button away.</strong><br>
  <a href="#installing-swictru">Install</a> &middot; <a href="#features">Features</a> &middot; <a href="#set-up-a-remote-shortcut">Remote shortcuts</a>
</p>

**Switch seamlessly to any of your recent apps, not just the last one.** After Google [removed Android TV's original Recent Apps switcher](https://android.googlesource.com/platform/frameworks/base/+/0e88d32b96526adc241ce7a0970e8177b4254810), we built SwictrU to do that one thing beautifully. With the overlay enabled, your remote shortcut brings up a slim row of tiles right over the app you're using, leaving the rest of the picture clear. Tap **OK** to jump back, or browse **Left** and **Right** to pick another app. No detour through Home.

## Installing SwictrU

SwictrU works alongside your launcher on Android TV and Google TV, including Google TV Streamer. Your app history stays on your TV.

**On your TV:** Open [Downloader by AFTVnews](https://www.aftvnews.com/downloader/), enter **1111756** in the URL field, then choose **Go** and **Install**.

**From a phone or computer:** [Download SwictrU.apk](https://github.com/code-cntrl/SwictrU-Releases/releases/latest/download/SwictrU.apk). Transfer it to the TV and open it with a file manager, or [install with ADB](android/switchru/README.md#install-with-adb).

Both options get the latest signed APK without a GitHub account.

1. **Enable Usage access.** Open SwictrU, choose **Open usage access**, turn on **SwictrU** and press **Back**. If the strip is empty, open another app and return to SwictrU.
2. **Add a shortcut (optional).** [Map a long press of OK or use the star button](#set-up-a-remote-shortcut) to open SwictrU without going through Home.

## Features

### Recent apps

Open SwictrU to see a strip of up to four app tiles along the bottom of the picture. Press **Left** or **Right** to browse, **OK** to open the highlighted app, or **Back** to stay where you are.

Scroll through up to **12 apps from the past seven days**, including sideloaded apps. Fading edges show when there's more to see. The strip fades away after **10 seconds** of inactivity.

### Quick Swap

Checking the scores during a match? Open SwictrU from the scores app and your player is already highlighted. Press **OK** to go back to the match. Repeat to return to the scores.

With [long-press OK mapped](#set-up-a-remote-shortcut), **hold** <kbd>OK</kbd> to show recent apps, **release**, then **tap** <kbd>OK</kbd> to swap.

<details>
<summary>Which apps appear, and which one gets highlighted?</summary>

The strip shows usage history, not running processes. SwictrU prefers TV launcher entries and includes sideloaded apps with a regular launcher entry. Home, Settings, SwictrU and apps Android marks as stopped are excluded. Reopening a stopped app makes it eligible again. Android and the app decide whether to resume or restart.

The order stays newest first. If the first tile is the current app, Quick Swap highlights the next one. From Home, with only one tile, or when the current app is unknown, it highlights the first tile. Reopening the visible strip keeps your selection.

</details>

### App settings

Highlight an app and press **D-pad Up** to open its **App info** screen in Android settings. To stop the app, choose **Force stop** there and confirm. SwictrU can't stop apps directly, and some system apps don't offer this option.

### Live Play

- **Keep watching while you browse.** Enable **Display over other apps** and use a [direct overlay shortcut](android/switchru/README.md#direct-overlay) to show the strip without opening a new activity over the player. Some players still pause when they lose input focus.
- **See what's playing.** Press **D-pad Down** on a tile, choose **Notification access** and enable **SwictrU**. Supported players show a **Playing** badge and any cover art they share. This is still artwork, not a live video preview. Pausing or stopping playback restores the normal tile.

## Set up a remote shortcut

**Google TV Streamer:** [Use the star button](android/switchru/README.md#remote-shortcuts) without installing a mapper.

**Long-press OK or a spare button:** Use [Button Mapper](https://play.google.com/store/apps/details?id=flar2.homebutton), [tvQuickActions](https://play.google.com/store/apps/details?id=dev.vodik7.tvquickactions) or another remote mapper.

1. Install the mapper on your TV. If prompted, enable the mapper's accessibility service in TV settings. SwictrU itself doesn't need this permission.
2. Select **Center/OK** or a spare remote button. Choose **Long press** and leave **Single tap** and **Double tap** at **Default**.
3. Choose **Open an app** and select **SwictrU**. Don't choose the mapper's own **Recent apps** action; it opens a different switcher.

If normal OK presses stop working, disable customization for that button and use a spare one instead.

## Remote controls

| Button | What it does |
| --- | --- |
| **Left / Right** | Browse recent apps. The selected tile lifts and gets a white ring. |
| **OK** | Open the selected app. |
| **Back** | Close the strip without switching apps. |
| **Up** | Open Android's **App info** for the selected app. |
| **Down** | Open setup for optional now-playing artwork. |

## Permissions and privacy

Only **Usage access** is required. **Display over other apps** and **Notification access** are optional and work independently. See [TV setup](android/switchru/README.md#tv-setup) to enable or revoke access.

SwictrU does not request network access, read notification text, or save usage history, media metadata or artwork to disk. It does not require root or an accessibility service.
