# Uninstall

This page is about removing Apps2Samsung itself. To remove an app from the TV, use **On the TV > Uninstall** in Apps2Samsung, or hold the app's tile on the TV and choose Remove.

## Remove the app

| Installed as | Remove it with |
|---|---|
| Windows, winget | `winget uninstall Apps2Samsung.Apps2Samsung` |
| Windows, zip | Delete the folder you unpacked. |
| Linux, `.deb` or `.rpm` | Your package manager, for example `sudo apt remove apps2samsung`. |
| Linux, AppImage or `.tar.gz` | Delete the file or the folder. |
| macOS | Drag Apps2Samsung from Applications to the Bin. |
| Android | Uninstall it like any other app. |
| iPhone | Remove it in SideStore or from the home screen. |
| Command line | Delete the `apps2samsung-cli` binary or folder. |

## Remove its data

Settings and signing certificates are kept outside the app, so they survive an update. Export a backup first (Settings > Backup and diagnostics) if you may want the certificates again: a new certificate means removing and reinstalling the apps on the TV that were signed with the old one.

| System | Settings and certificates | Logs and downloads |
|---|---|---|
| Windows | `%APPDATA%\Apps2Samsung` | In the app's own folder |
| macOS | `~/.config/Apps2Samsung` | `~/Library/Logs/Apps2Samsung`, `~/Library/Caches/Apps2Samsung` |
| Linux | `~/.config/Apps2Samsung` | `~/.local/state/Apps2Samsung`, `~/.cache/Apps2Samsung` |

On Android and iPhone the data goes with the app when you uninstall it. The command-line tool shares the desktop app's folder.

Apps you installed on the TV keep working after Apps2Samsung is gone.
