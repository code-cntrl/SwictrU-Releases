# SwictrU

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="branding/SwictrU-banner.png">
    <img src="branding/SwictrU-swap.gif" alt="SwictrU Spotlight banner" width="320">
  </picture>
</p>

SwictrU is a recent-app switcher for Android TV and Google TV.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="media/recent-apps.png">
    <img src="media/recent-apps.gif" alt="SwictrU moves the white focus ring between recent apps as you browse left and right" width="920">
  </picture>
</p>

## Install the release

You'll need an Android TV or Google TV device with Leanback support.

[Download the latest signed SwictrU.apk](https://github.com/code-cntrl/SwictrU-Releases/releases/latest/download/SwictrU.apk). Transfer it to the TV and open it with a file manager, or install it from a computer using ADB.

### Install with Downloader

Open [Downloader by AFTVnews](https://www.aftvnews.com/downloader/) on your TV, enter **1111756** in the URL field, choose **Go**, then select **Install**. The [code](https://aftv.news/1111756+) points to the latest signed APK, so you can use it again for updates.

### Install with ADB

Install Android SDK Platform Tools and put `platform-tools` on your `PATH`. Connect and authorize the TV for ADB. Open PowerShell in the download directory, run `adb devices` and replace `SERIAL` with the TV's identifier:

```powershell
$serial = 'SERIAL'
adb -s $serial install -r .\SwictrU.apk
adb -s $serial shell am start -n dev.tvdashboard.app/.DashboardActivity
```

`dev.tvdashboard.app` is SwictrU's original Android package ID. The signed release can update the original test build in place. Android may reject an update over a build signed with a different key.

### TV setup

| Permission | Status | What it enables | How to turn it on |
| --- | --- | --- | --- |
| **Usage access** | **Required** | Recent apps and Quick Swap | On first launch, choose **Open usage access**, enable **SwictrU** and press **Back**. |
| **Display over other apps** | Optional | The strip over the current app | In **Special app access**, choose **Display over other apps** and enable **SwictrU**. |
| **Notification access** | Optional | The **Playing** badge and cover art | Press **D-pad Down** on a tile, choose **Notification access** and enable **SwictrU**. |

Change or revoke access under **Settings > Apps > Special app access**. If the list is empty, open another app and return to SwictrU. If long-press OK isn't mapped, holding **OK** on a tile opens overlay settings when overlay access is off.

Android requires notification access to discover media sessions. SwictrU doesn't read notification text. It uses only artwork supplied by the player, not screenshots or live video. [See how SwictrU handles your data](../../README.md#permissions-and-privacy).

## Features

| Feature | How to use it | Demo |
| --- | --- | :---: |
| [Recent apps](../../README.md#recent-apps) | Browse with **Left / Right**. Press **OK** to open or **Back** to dismiss. | <picture><source media="(prefers-reduced-motion: reduce)" srcset="media/recent-apps.png"><img src="media/recent-apps.gif" alt="Browsing recent apps with the D-pad" width="360"></picture> |
| [Quick Swap](../../README.md#quick-swap) | Press **OK** to return to your previous app. | <picture><source media="(prefers-reduced-motion: reduce)" srcset="media/quick-swap.png"><img src="media/quick-swap.gif" alt="Switching between the gallery and music player" width="360"></picture> |
| [App settings](../../README.md#app-settings) | **D-pad Up** opens **App info**. | <picture><source media="(prefers-reduced-motion: reduce)" srcset="media/app-info.png"><img src="media/app-info.gif" alt="Opening Android App info for Live TV" width="360"></picture> |
| [Live Play](../../README.md#live-play) | **D-pad Down** sets up cover art and the **Playing** badge. | <picture><source media="(prefers-reduced-motion: reduce)" srcset="media/live-play.png"><img src="media/live-play.gif" alt="Cover art and the Playing badge change with playback" width="360"></picture> |

See the full [remote controls](../../README.md#remote-controls).

## Remote shortcuts

SwictrU does not intercept buttons globally. External mappers may require their own permissions or paid features.

- **Google TV Streamer:** Hold the [star button](https://support.google.com/chromecast/answer/15157668?hl=en) and choose **Open a Favorite App > SwictrU > Create shortcut** if listed. This replaces the existing star shortcut.
- **Button Mapper:** Select **Center/OK** (`DPAD_CENTER`). If it isn't listed, choose **Add Buttons** and press it on the remote. Turn on **Customize**, choose **Long press**, then select **SwictrU** from the applications list. Leave single and double taps at **Default**. If ordinary taps stop working, disable customization for that key and choose another.
- **tvQuickActions or another mapper:** [Set up an app shortcut](../../README.md#set-up-a-remote-shortcut) to launch **SwictrU**, not the mapper's built-in recent-apps panel.

An app shortcut starts an Android activity, which can briefly pause the player even with overlay access. If playback stays paused, try a [direct overlay](#direct-overlay) instead.

## Direct overlay

Enable **Usage access** and **Display over other apps** first. In a mapper that supports explicit broadcasts, such as [tvQuickActions](https://tvdevinfo.com/tvquickactions/custom/intent/), assign these fields to a remote gesture. Leave data and extras empty.

| Field | Value |
| --- | --- |
| Type | Broadcast receiver, not activity |
| Action | `dev.tvdashboard.app.SHOW_RECENTS` |
| Package | `dev.tvdashboard.app` |
| Class | `dev.tvdashboard.app.OverlayReceiver` |

To try it from the same ADB session, leave a player open on the unlocked TV and run:

```powershell
adb -s $serial shell am broadcast -a dev.tvdashboard.app.SHOW_RECENTS -n dev.tvdashboard.app/.OverlayReceiver
```

The broadcast only shows the strip, without starting an activity over the player. Use the remote to select and open an app as usual. SwictrU never sends playback commands, but some players pause when they lose input focus. Protected screens such as **App info** may hide overlays.
