# 🖼️ Installer Walkthrough

This page walks you through the **entire Jellyfin 2 Samsung installation process**, from launching the installer to configuring advanced settings.

If you prefer a visual guide, you’re in the right place.

---

## 🚀 Installation Flow

### 1️⃣ Launch the Tool

When you start the installer, it automatically scans your local network for compatible Samsung TVs.

<img width="582" height="442" alt="image" src="https://github.com/user-attachments/assets/b161bacc-2bc6-46f5-b5a3-94662c075a54" />

---

### 2️⃣ Select Release

Choose the **release** you want to install.

<img width="582" height="442" alt="image" src="https://github.com/user-attachments/assets/bbc6cbb8-0a93-4451-b297-7602016cb560" />

---

### 3️⃣ Pick a Version

Select the specific Jellyfin version you want to install on your TV.

<img width="582" height="442" alt="image" src="https://github.com/user-attachments/assets/02f34ba8-d9b1-4246-8607-ee5388d25453" />

---

### 4️⃣ Select Your TV

Detected Samsung TVs will appear automatically.  
If your TV is not found, you can manually enter its IP address.

<img width="582" height="442" alt="image" src="https://github.com/user-attachments/assets/ab0ec384-e176-495f-a4c8-22bc0eee7a73" />

<img width="420" alt="Manual IP Entry" src="https://github.com/user-attachments/assets/88a975b9-e590-4c46-93ac-838f728bdb72" />

---

### 5️⃣ Installation in Progress

Once started, the installer takes care of everything:

- Certificate handling
- App signing
- Deployment to your TV

<img width="582" height="442" alt="image" src="https://github.com/user-attachments/assets/353bb792-d7fb-4d0b-bfe5-dbcb9a0df41e" />

---

## 🔐 Certificate Login (Only When Required)

A Samsung account is **only required** when a new certificate must be generated  
(for example, when installing modified packages or enabling plugins).

<img width="400" alt="Samsung Login Email" src="https://github.com/user-attachments/assets/b32a5873-a9d5-4f1e-9266-69f33961917f" />
<img width="400" alt="Samsung Login Password" src="https://github.com/user-attachments/assets/9ad45a0a-f091-4eb6-94e8-eb0f381816d2" />

---

## ⚙️ Application Settings

<img height="520" alt="image" src="https://github.com/user-attachments/assets/b6662bc8-9841-4c93-8f64-348215d5ea9b" />

These settings control how the installer behaves and how Jellyfin is installed on your TV.  
Most users can safely leave the defaults unchanged.

---

### 🌐 Interface

- **Language**  
  Select the installer interface language.

---

### 🔐 Certificates & Security

- **Certificate**  
  Choose the certificate used to sign and install packages.
- **Force new certificate**  
  Generates a new Samsung certificate if required.

---

### 📡 Network & TV Connection

- **Local IP**  
  Used when enabling Developer Mode on the TV.
- **Right-to-left reading**  
  Reverses the IP address for Arabic / Hebrew locales.

---

### 📦 Installation Behavior

- **Overwrite existing version**  
  Attempts to overwrite an already installed app.
- **Open after installation**  
  Automatically launches Jellyfin on the TV once installation finishes.
- **Preserve WGT file**  
  Keeps the downloaded or modified `.wgt` file (useful for debugging).

---

## 🖥️ Jellyfin Configuration Screens

These settings allow you to **preconfigure Jellyfin** before it is installed on the TV, so no setup is required afterward.

---

### 🗄️ Server Settings

Configure the Jellyfin server connection, users, and plugin handling.

<img height="520" alt="image" src="https://github.com/user-attachments/assets/106efa81-2164-4de6-8742-b798ce904267" />

---

### ▶️ Playback Settings

Control playback behavior, subtitles, audio preferences, and user experience.

<img height="520" alt="image" src="https://github.com/user-attachments/assets/e3fdbabb-60e5-4dfd-a8e8-78cbd10641e3" />

---

### 🎨 CSS Style

Apply custom CSS styling to the Jellyfin interface on your TV.

<img height="520" alt="image" src="https://github.com/user-attachments/assets/f737c7f1-1b36-416f-a3ff-07d45c554d0e" />

---

## ✅ What Happens Next?

Once installation finishes:

- Jellyfin appears on your Samsung TV
- The app can launch automatically
- Configuration is already applied (if enabled)

<img width="526" height="286" alt="Screenshot 2026-01-17 200539" src="https://github.com/user-attachments/assets/4168d77b-042d-4668-b272-d6f6c3ecbeb9" />

You’re ready to start streaming 🎬
