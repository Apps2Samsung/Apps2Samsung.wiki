# Settings and app customization

The Settings tab has five sections: Installing, App customization, Language, Backup and diagnostics, and Advanced. The phone app has the same settings, laid out as pages.

![The Settings tab, section Installing](images/07-settings.png)

At the top of Settings: **Check for updates** and **Beta updates**. With Beta updates on, the app also offers new beta versions of itself.

## Installing

**Signing**: which certificate signs what you install.

| Setting | What it does |
|---|---|
| Samsung certificate | Made for this TV with your Samsung account. Every TV accepts it. |
| Tizen certificate | No Samsung account and no device ID: made on this device. Some TVs accept it, others refuse it and say so. |
| Level | Automatic uses Public and switches to Partner only when an app needs a restricted privilege, a VPN app for example. Choose Public or Partner to force one. |
| Own certificate | Sign every install with a certificate you put in the certificate folder yourself. |
| Always create a new certificate | Signs in to Samsung on every install, even when a saved certificate fits this TV. Leave it off unless signing fails. |

You can also make the certificate for the selected TV ahead of time, so the first install does not stop for a sign-in.

**Every install**

| Setting | What it does |
|---|---|
| Uninstall installed version first | Removes the version on the TV before installing. The app starts fresh and you sign in again. |
| Install over installed version | Replaces the version on the TV and keeps its settings and sign-in. Uninstalls first only if the TV refuses. |
| Open the app when done | Starts the app on the TV once it is installed. |
| Preserve WGT/TPK file | Keeps the downloaded package on this device after installing. |

**Your sources**: repositories, releases, direct `.wgt`/`.tpk` links and `.json` feeds you add yourself. Their apps are listed in the catalog next to the community apps, and each refresh reads them again.

The switches for adult-only apps, apps that gain root and closed-source apps are not here: they are in the **⋯** menu on the Install tab.

## Language

The language of the app, 31 to choose from. The app starts in your system's language. "Reverse IP (for Arabic/Hebrew)" is for TVs that store the Host PC IP back to front.

## Advanced

| Setting | What it does |
|---|---|
| Local IP | The address of this device that the TV has to know as Host PC IP. Change it when the app picked the wrong network adapter. |
| GitHub Token (PAT) | Optional. Prevents GitHub's rate limit when the app fetches releases. |
| Extra TV device IDs | Optional. One DUID per line: the certificate then covers those TVs too, so you sign in to Samsung less often. |
| Skip Developer Mode checks | Installs without checking the TV first. Only for a TV the checks get wrong. |

## Backup and diagnostics

- **Certificate backups**: every certificate is backed up as soon as it is made. "Back up now" makes one on demand.
- **Saved TVs**: the app list of a TV is saved each time On the TV reads it. A restore installs those apps again from the catalog, on the same TV or another one.
- **Backup & restore**: settings and certificates in one file, to move between a PC, a Mac and a phone. The certificate can also be exported and imported on its own.
- **Diagnostics**: View debug log, Open Logs Folder, and Get the TV-Store log (TV-Store has to be open on the TV).

![Settings, section Backup and diagnostics](images/12-backup.png)

## App customization

Changes here are built into the app the next time you install it. An app already on the TV keeps its old settings until you install it again.

- **All apps**: App icons. Give an app its own launcher icon, your own PNG or the bundled 16:9 tile where there is one.
- **Per app**: Jellyfin, TizenTube, and the apps that ask for their own settings (channels for the TV app, a key for ImmiTV, cameras for Camera PiP).

![Settings, section App customization](images/08-app-customization.png)

Apps from the community catalog that need a value (an API key, a server address, a port) ask for it in a short form before the install and remember it for the next update.

### Jellyfin

These settings apply only to the official Jellyfin client, not to forks or other apps.

**Server**

- **Input Mode**: Server IP (`http://192.168.1.12:8096`, optionally with a path such as `/jellyfin`) or Server URL (`https://my.jellyfin.example`).
- **Test Server** checks that this device reaches the server. Avoid `.local` (mDNS) names: Samsung TVs do not resolve them reliably.
- **Auto-Login**: your Jellyfin username and password. "Test Login" checks them and fetches the users; tick the users to set up. The TV then opens Jellyfin signed in.
- **Server plugins**: with "Download Jellyfin plugins" on, the desktop app copies the client scripts of the supported plugins from your server, converts them so the TV can run them, and builds them into the app. Untick any you do not want. Supported: Jellyfin Enhanced, Editor's Choice, Media Bar, Home Screen Sections, NotifySync, Media Carousel and KefinTweaks. This needs Tizen 4 or newer and is desktop only. A plugin update on the server reaches the TV when you install Jellyfin again.
- **Enable TV Debug** and **Open TV Log**: the Jellyfin app on the TV sends its console messages to this computer while it runs.
- **Fix YouTube Plugin (Error 153)**: makes YouTube trailers play in the Jellyfin app.

![Jellyfin settings, Server](images/09-jellyfin-server.png)

**Playback**: the defaults the app starts with on the TV. Backdrops, theme songs and theme videos, backdrop screensaver, details banner, cinema mode, next up, external video players, skip intros, audio and subtitle language, theme and subtitle mode.

![Jellyfin settings, Playback](images/10-jellyfin-playback.png)

**CSS Style**: custom CSS for the Jellyfin app, typed in or loaded with `@import`. "Validate CSS" checks it. JellyThemes lists ready-made themes: click one to insert it.

![Jellyfin settings, CSS Style](images/11-jellyfin-css.png)

### TizenTube

**TizenTube Cobalt network fix**: only for TizenTube Cobalt builds. On some TVs (Tizen 9, 2025 and newer) Cobalt cannot reach TizenTube's proxy on 127.0.0.2 and the app opens on a network error. With this on, the TV's own network address is written into the app. Reserve a fixed IP for the TV in your router, because the app stops working when the TV gets another address.
