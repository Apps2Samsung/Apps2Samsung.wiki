# Apps2Samsung wiki

Apps2Samsung installs apps on Samsung devices that run Tizen: Smart TVs, projectors and smart monitors. Jellyfin, Moonfin, Litefin, TizenTube, the community catalog of 130+ apps, or your own `.wgt` or `.tpk`. It finds the TV, makes the signing certificate and installs. You never open Tizen Studio.

It runs on Windows, Linux, macOS, Android and iPhone, and as a command-line tool. The project used to be called Jellyfin 2 Samsung.

## Quick start

1. Get the app for your device: see [Get it](https://github.com/Apps2Samsung/Apps2Samsung#get-it) in the README.
2. Put the TV in Developer Mode: [how to](./FAQ#-how-to-enable-developer-mode-on-your-tv).
3. Open Apps2Samsung and pick the TV. If the TV is not ready, the app says what is still wrong and walks you through it.
4. Pick an app from the catalog, or a file of your own, and press Install.

The first install signs you in to Samsung once to make a signing certificate. It is reused for every install after that.

A [video walkthrough](https://www.youtube.com/watch?v=_8mSV5pW-ic) shows an install from start to finish. It was recorded with an older version, so the screens look different, but the steps on the TV are the same.

## Pages

- [Walkthrough](./Screenshots): the screens of the app, in the order you meet them.
- [FAQ](./FAQ): Developer Mode, certificates, updating, and what the common errors mean.
- [Settings and app customization](./Configuration): every setting, and the Jellyfin options.
- [Other ways to install](./Alternatives): TizenBrew and a Docker installer.
- [Uninstall](./Remove): removing Apps2Samsung from your computer or phone.

## Related

- [TV-Store](https://github.com/Apps2Samsung/TV-Store): the catalog on the TV itself. Install it once from Apps2Samsung and the TV installs apps on its own.
- [tizen-community-packages](https://github.com/Apps2Samsung/tizen-community-packages): the community apps and their manifests. This is where you add an app to the catalog.
- Command line: see [Command line](https://github.com/Apps2Samsung/Apps2Samsung#command-line) in the README, or run `apps2samsung-cli --help`.

## Help and community

- Bugs and feature requests: [Issues](https://github.com/Apps2Samsung/Apps2Samsung/issues). Attach the log: Settings > Backup and diagnostics > View debug log.
- Questions and ideas: [Discussions](https://github.com/Apps2Samsung/Apps2Samsung/discussions), [Discord](https://discord.gg/7mga3zh8Cv) or [Reddit](https://www.reddit.com/r/Apps2Samsung/).
- Translations: [Crowdin](https://crowdin.com/project/jellyfin2samsung).

## Support the project

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/M4M71JOT9R)
