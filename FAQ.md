# FAQ

## Developer Mode

### 🧭 How to Enable Developer Mode on Your TV

The app has this guide built in: when a TV is not ready, press **Fix Developer Mode** on the TV card. It shows which step is missing and checks the TV again every few seconds.

<img src="images/phone-not-ready.png" width="270" alt="A TV with Developer Mode off"> <img src="images/phone-dev-mode-guide.png" width="270" alt="The Developer Mode guide">

1. **Open Apps on the TV.** Press the Home button, then go to Apps.
   - **Tizen 10:** in Apps, scroll down to **App Settings** first, then type the code there.
2. **Type 1 2 3 4 5.** Use the number keys, or the on-screen number pad on a remote without them (the **123** button).
3. **Switch Developer Mode on** in the window that opens.
4. **Enter the IP address of the device that runs Apps2Samsung** in **Host PC IP**, then OK. The app shows this address in its guide.
5. **Restart the TV.** Hold the power button until the logo shows, or unplug the TV for 30 seconds.

If the TV still does not accept installs after the restart, unplug it for a minute or two and try again. A TV that only went to standby has not restarted.

### What is my local IP address?

It usually looks like `192.168.x.x` or `10.0.x.x`. The app shows the one it uses, and you can change it under Settings > Advanced > Local IP.

- **Windows:** `ipconfig` in a Command Prompt, the line "IPv4 Address".
- **macOS and Linux:** `ip addr` or `ifconfig` in a terminal.
- **Phone:** the Wi-Fi details in the phone's settings.

The TV and the device that runs Apps2Samsung have to be on the same network.

### The IP is in reversed order on the TV

Some TVs set to a right-to-left language store the address back to front: you typed `192.168.1.2` and the TV shows `2.1.168.192`. Turn Developer Mode off and on again and type your IP in reversed order. Settings > Language has "Reverse IP (for Arabic/Hebrew)" for the app's side of this.

### Host PC IP is 127.0.0.1

That is how a TV is set up for [TV-Store](https://github.com/Apps2Samsung/TV-Store) or for an app that runs as root. Apps2Samsung then reaches the TV through TV-Store's relay. On the TV, open TV-Store, go to Settings and turn on "Connect from Apps2Samsung". TV-Store has to be open on the TV while Apps2Samsung installs.

Without TV-Store, set Host PC IP back to your device's address and restart the TV.

### "Could not read a valid TV DUID"

Developer Mode is on, but the TV's developer connection did not answer properly. Check that Host PC IP is this device's address, restart the TV fully, and update Apps2Samsung: from 3.3.1-beta on it reads the answer of some 2024 Tizen 8 models that older versions tripped over.

## Certificates

### Do I need a Samsung account?

For a **Samsung certificate**, yes. It is made for your TV with your Samsung account and every TV accepts it. You sign in once, the certificate is saved and reused. You can make an account [here](https://v3.account.samsung.com/dashboard/intro).

A **Tizen certificate** needs no account: it is made on your device. Some TVs accept it, others refuse it and say so. Choose it under Settings > Installing > Signing.

### Can I reuse a certificate?

Yes. The app reuses the saved certificate as long as it covers the TV and has not expired. To use it on another device, export it under Settings > Backup and diagnostics and import it there. One certificate can cover several TVs: add their device IDs under Settings > Advanced > Extra TV device IDs before the certificate is made.

### "Author certificate not match"

The app on the TV was signed with a different certificate than the one you install with now, for example because it was installed from another computer. Remove the app from the TV first (the app offers this, or use On the TV > Uninstall), then install again. Removing an app also removes its data on the TV.

### The Samsung sign-in page says "Access denied"

Firefox with strict tracking protection is refused by Samsung's sign-in page. Use the "copy sign-in link" button in the certificate window and open the link in another browser.

## Installing and updating

### How do I update an app on the TV?

Open **On the TV**. Every installed app shows the catalog's version next to its own, with an **Update** button when there is a newer one, and **Update all** for everything at once. Updating with the same certificate keeps the app's settings and sign-in, unless Settings > Installing > "Uninstall installed version first" is on.

### How do I update Jellyfin?

Every Jellyfin build reports version 0.1.0 to the TV, so from 3.3.1-beta on the app compares the jellyfin-web version inside the build instead. A Jellyfin that was installed with an older Apps2Samsung, or from another device, shows "Version on the TV not known". Install it once more and it is tracked from then on.

Plugins, your server address and custom CSS are built into the app at install time. To pick up a newer plugin version from your server, install Jellyfin again from the desktop app.

### Can I install my own app?

Yes: **Install a file…** on the Install tab takes any `.wgt` or `.tpk`. You can also add a GitHub repository, a release, a direct link or a `.json` feed as a source under Settings > Installing > Your sources. Its apps then sit in the catalog.

### "403 (rate limit exceeded)"

GitHub limits how often an anonymous client may ask for releases. Wait 15 to 30 minutes, or add a GitHub token under Settings > Advanced > GitHub Token (PAT).

### The TV is not found

1. The TV is on, not in standby.
2. The TV and this device are on the same network. A guest network or a VPN on this device often blocks it.
3. Developer Mode is on and Host PC IP is this device's address.
4. Add the TV by its address: **Add TV by IP…** in the **⋯** menu on the Install tab.

On an iPhone, allow **Local Network** access for Apps2Samsung in the iOS settings.

### Which TVs are supported?

Samsung devices that run Tizen: TVs from 2015 on, projectors and smart monitors. TVs from before 2015 (Orsay) are not supported. Plugins for Jellyfin need Tizen 4 or newer.

## The app itself

### Windows Smart App Control blocks Apps2Samsung

Windows 11 with Smart App Control on refuses programs that are not signed, and Apps2Samsung is not signed yet. There is no "run anyway" button. Signing is on its way, see the [code signing policy](https://github.com/Apps2Samsung/Apps2Samsung/blob/HEAD/CODE_SIGNING_POLICY.md).

Until then the only way to start the app on such a PC is to turn Smart App Control off: **Windows Security > App & browser control > Smart App Control settings > Off**. Think before you do: on many Windows 11 builds it cannot be turned back on without resetting Windows.

## Something else

Ask in [Discussions](https://github.com/Apps2Samsung/Apps2Samsung/discussions) or on [Discord](https://discord.gg/7mga3zh8Cv). For a bug, open an [issue](https://github.com/Apps2Samsung/Apps2Samsung/issues) with the log from Settings > Backup and diagnostics > View debug log.
