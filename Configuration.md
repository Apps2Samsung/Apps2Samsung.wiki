# ⚙️ Configuration & Jellyfin Settings

This page explains all configuration options available in **Jellyfin 2 Samsung**.

---

## 🌐 Language

Select the language used by the installer interface.

---

## 🔐 Certificates

Certificates are required by Samsung to install apps.

The installer can:
- Reuse existing certificates
- Generate new certificates automatically
- Force Samsung login when required

⚠️ A Samsung account is only required when generating a **new** certificate.

---

## 🧠 Advanced Options

- **Custom WGT** – install your own `.wgt` files
- **Overwrite Existing Version**
- **Open After Installation**
- **Remove Old Jellyfin Versions** (TV dependent)
- **Right-to-Left IP Support**
- **Preconfigure Jellyfin**

---

## 📝 Jellyfin Configuration

Preconfigure Jellyfin so no setup is needed on the TV.
(Write out the option -TODO)

---

## 🔌 Jellyfin Plugins

Installed Jellyfin plugins are:
- Automatically detected
- Patched for Samsung TV compatibility
- Included in the installed app

This enables features not normally available on Tizen TVs.

---

## 🧪 Debug Mode

Enable **TV Debug** to open a WebSocket connection for troubleshooting startup or playback issues.

---

## 📺 Fix YouTube Plugin (Error 153)

To resolve Error 153, you'll need to set up a Docker container for the [YouTube (Download/Stream) TV Service](https://github.com/Jellyfin2Samsung/yt-dlp-tv). This lightweight service acts as a bridge between Jellyfin and YouTube content.

## Setup Steps

1. **Deploy the container** — Start the yt-dlp-tv Docker container using your preferred method (Docker Compose, Portainer, or command line)

2. **Configure Jellyfin** — Enter the container's server address in the YouTube plugin settings when prompted

3. **Done!** — Your YouTube integration should now work properly

## What to Expect

Trailers will take slightly longer to load since they're now downloaded and streamed through the container rather than accessed directly. However, this workaround successfully restores trailer functionality.

---

**Note:** Keep the container running at all times for uninterrupted trailer playback.
