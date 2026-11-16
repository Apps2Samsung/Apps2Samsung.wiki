# Walkthrough

The screens of Apps2Samsung in the order you meet them. The desktop app has five tabs: **Install**, **On the TV**, **TV-Store**, **Remote** and **Settings**. The phone app has the same screens in a layout that fits a phone.

The pictures show the desktop app, version 3.3.1, connected to a Tizen 10 TV emulator.

## 1. Pick the TV

When the app starts it scans your network for Samsung TVs. The TV card at the top shows the TV it found and whether it is ready for an install. Click the TV at the top left to choose another one or to enter an IP address by hand.

![The Install tab with the TV card and the catalog](images/01-install.png)

The **⋯** menu at the top right has **Rescan for TVs**, **Add TV by IP…**, **TV information** and **TV toolbox**, and the switches for which apps the catalog shows.

![The More menu on the Install tab](images/03-more-menu.png)

If the TV is not ready, the card says why: Developer Mode is off, Host PC IP points at another device, or the TV needs a restart. Press **Fix Developer Mode** on the card and the built-in guide shows the steps, with the IP address to enter, and checks the TV again every few seconds. See [How to enable Developer Mode](./FAQ#-how-to-enable-developer-mode-on-your-tv).

<img src="images/phone-not-ready.png" width="270" alt="A TV with Developer Mode off, on the phone"> <img src="images/phone-dev-mode-guide.png" width="270" alt="The Developer Mode guide, on the phone">

## 2. Pick an app

The **Install** tab lists the catalog: Jellyfin and its builds, Moonfin, Litefin, TizenTube, and the community apps, with a search box and categories. Badges tell you what an app does: `18+`, `root`, `self-updating`, `closed source`. Adult-only apps stay hidden until you turn them on in the **⋯** menu. Root and closed-source apps can be hidden there.

Click an app for its description, the files it offers and the Tizen version each needs. An app with several builds, such as Jellyfin, lets you pick the one for your server and TV.

![The detail window of an app, with its builds](images/02-app-detail.png)

**Install a file…** installs a `.wgt` or `.tpk` of your own.

## 3. Install

Press Install. The app downloads the package, applies your settings to it, signs it and sends it to the TV. A list of steps shows where it is.

The first time, a browser window opens to sign in to Samsung. That makes the signing certificate, which is saved and reused. With a Tizen certificate (Settings > Installing) there is no sign-in at all.

Apps that need something from you (an API key, a server address) ask for it in a short form before the install starts.

When it is done the app opens on the TV, if "Open the app when done" is on.

## 4. On the TV

Lists what is installed on the TV, with the catalog's version next to each app.

- **Update** on an app with a newer version, **Update all** for every one of them.
- **Open**, **Stop** and **Uninstall**.
- **Debug** starts the app in debug mode and opens a console on it.
- **Restore apps…** installs a saved app list again, on this TV or another one. **Save this app list to a file…** keeps one.
- **Remove leftover…** clears a partial install by its package id.

![On the TV: the installed apps, with an update waiting](images/04-on-the-tv.png)

## 5. TV-Store

[TV-Store](https://github.com/Apps2Samsung/TV-Store) is the catalog on the TV itself. This tab checks the TV's setup and has three actions:

- **Arm TV-Store** hands your signing certificate to TV-Store once. After that the TV signs and installs apps on its own.
- **Send sources to TV** lets TV-Store list your signed repositories.
- **Send a package** puts a `.wgt` or `.tpk` of your own on the TV's screen, to install there.

## 6. Remote

A remote control for the TV: navigation, OK, Back, Home, volume, channels, playback, number keys and power. You can type on the TV from your keyboard, also into apps that draw their own keyboard, such as YouTube. This works without Developer Mode. The TV asks whether it allows the connection.

![The Remote tab](images/06-remote.png)

## 7. Settings

Certificate and install options, your own sources, language, backup and logs, and the settings that are built into an app such as Jellyfin. All of it is on the [Settings and app customization](./Configuration) page.

![The Settings tab, section Installing](images/07-settings.png)

## On the phone

The Android and iPhone apps have the same five tabs at the bottom of the screen.

<img src="images/phone-install.png" width="270" alt="Install tab on the phone"> <img src="images/phone-app-sheet.png" width="270" alt="An app's sheet on the phone"> <img src="images/phone-on-the-tv.png" width="270" alt="On the TV on the phone">

<img src="images/phone-settings.png" width="270" alt="Settings on the phone"> <img src="images/phone-jellyfin.png" width="270" alt="Jellyfin server settings on the phone">

The phone has no plugin step for Jellyfin: its Jellyfin page sets the server, auto-login, the YouTube fix and custom CSS.

## TV information and TV toolbox

Both are in the **⋯** menu on the Install tab.

- **TV information** shows the model, Tizen version, device ID (DUID) and Developer Mode state.
- **TV toolbox** is for a TV you own: open any app by its ID, hidden ones included, sign a package without installing it, clear leftover package files from the TV, and send service-menu key combinations. Some of it uses a small debug agent that the app installs on the TV.
