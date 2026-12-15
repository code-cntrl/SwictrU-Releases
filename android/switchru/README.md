# SwictrU

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="branding/SwictrU-banner.png">
    <img src="branding/SwictrU-swap.gif" alt="SwictrU Spotlight banner" width="320">
  </picture>
</p>

SwictrU is a recent-app switcher for Android TV and Google TV.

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

1. **Usage access (required):** On first launch, choose **Open usage access**, enable **SwictrU**, then press **Back**. If the list is empty, open another app and return to SwictrU.
2. **Display over other apps (optional):** Go to **Settings > Apps > Special app access > Display over other apps** and enable **SwictrU**. If long-press OK is not mapped, you can also hold **OK** on a tile to open this setting while overlay mode is off. Without this permission, launch SwictrU as a regular app.
3. **Now-playing artwork (optional):** Press **Down** on a tile, choose **Notification access** and enable **SwictrU**. Return to the player and reopen the strip. If the TV does not offer this permission, the switcher still works.

To revoke a permission, return to its entry under **Settings > Apps > Special app access** and turn off **SwictrU**.

Android requires broad notification access for SwictrU to discover media sessions. SwictrU disables all notification categories on devices that support filtering. While the strip is visible, it checks playback status and uses only artwork embedded in the session or readable thumbnails from the player itself. It does not follow web or file URLs. Players that do not report active playback keep their normal tiles.

## Features

| Feature | How to use it |
| --- | --- |
| [Recent apps](../../README.md#recent-apps) | Browse with **Left / Right** and press **OK** to open an app. Press **Back** to close the strip or let it fade after 10 seconds. |
| [Quick Swap](../../README.md#quick-swap) | Open SwictrU over an app and press **OK** to return to the previous app. |
| [App settings](../../README.md#app-settings) | Highlight an app and press **D-pad Up** to open Android's **App info**. |
| [Live Play](../../README.md#live-play) | Use the [direct overlay](#direct-overlay) while watching. Press **D-pad Down** to set up the **Playing** badge and artwork. |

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
